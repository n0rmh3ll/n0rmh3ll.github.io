---
title: "Argo CD – Project-scoped cluster delete permission can delete clusters in other projects"
date: 2026-02-04
draft: false
weight: 4
project: "Argo CD"
ghsa: "GHSA-6c4p-9wpr-wr48"
cve: ""
severity: "Critical"
vector: "CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:H/A:H"
cvss_version: "3.1"
disclosed: "2026-02-04"
status: "Draft"
affected: "argo-cd/v2 >= 2.4.0; argo-cd/v3 >= 3.0.0, < 3.4.17 || >= 3.5.0, < 3.5.11 || >= 3.6.0, < 3.6.5"
patched: "v3.4.17, v3.5.11, v3.6.5"
cwe: ["CWE-863"]
description: "A user allowed to delete clusters in one project can delete clusters belonging to other projects. Name-based deletion authorizes one cluster then deletes every same-name cluster using that cluster's project for each check."
tags: ["Argo CD", "RBAC", "Authorization Bypass", "Kubernetes"]
---

## Summary

A user who may delete clusters in one project can delete clusters that belong to other projects, and unscoped clusters. When a delete request names a cluster by name, Argo CD checks the user's permission against the project of only one matching cluster, then deletes every cluster with that name using that same project for each check. An attacker can register a cluster in their own project with the same name as the target cluster and delete both by name.

Over the gRPC API (used by the `argocd` CLI) no shared name is needed: a request that gives the attacker's own cluster URL together with the target cluster's name is checked against the attacker's project and deletes the target. Deleting the target cluster directly by its URL is correctly denied.

All versions from v2.4.0 onward are affected; v2.3.17 and earlier are not. The issue was introduced in `f21336c` (#8823), which added deleting clusters by name.

## Technical details

The attacker needs an Argo CD account with:

- `clusters, delete` permission on a project-scoped pattern such as `<project>/*`
- permission to register a cluster in that project (for the same-name variant)
- the name of the target cluster

The exact vulnerable loop:

- `getClusterWith403IfNotExist` authorizes one cluster.
- `GetClusterServersByName` enumerates all same-name servers.
- `enforceAndDelete(..., c.Project)` reuses the first cluster's project for every delete.

The attacker can force the collision: with cluster update/create in one project, register a same display name so lookup order selects the attacker cluster first (e.g. `aaa-`/`zzz-` name ordering).

The deleted cluster's stored connection settings and credentials are removed, and applications in other projects that deploy to it stop syncing until an administrator registers it again. A declaratively managed cluster Secret is not deleted, but it is unregistered from Argo CD in the same way.

Rotating cluster credentials by name had the same flawed permission check. It only ever acted on the cluster the user was allowed to update, so no other project's credentials were rotated.

This is not CVE-2023-23947 — that issue was out-of-bounds updates; this is delete-by-name aggregation / project reuse.

Further detail from related reports:

- Name lookup at `server/cluster/cluster.go` (~252–261 / 226–266) takes the first match; delete (~357–382 / 351–367) expands via `util/settings/cluster_informer.go` (~160–177) to every same-name server and reuses that first cluster's `Project` for each RBAC check. DB delete is by server URL with no later project check (`util/db/cluster.go` ~359–371).
- Direct server-URL `DELETE` of the victim returns 403 while name-based `DELETE` returns 200.
- Both Secrets can remain on disk with `argocd.argoproj.io/secret-type=cluster` cleared so they disappear from the cluster API.

## Patches

A patch for this vulnerability has been released in the following Argo CD versions:

- v3.6.5
- v3.5.11
- v3.4.17

The fix checks the user's permission against each cluster's own project before deleting it or rotating its credentials.

## Workarounds

Grant `clusters, delete` only on exact cluster URLs (for example `my-project/https://api.example.com:6443`), not on project-wide patterns such as `my-project/*`. The permission check in this bug uses the target cluster's URL, so an exact-URL grant does not match it. Alternatively, remove `clusters, delete` from users who should not be able to affect clusters in other projects.

## References

- [GHSA-6c4p-9wpr-wr48](https://github.com/advisories/GHSA-6c4p-9wpr-wr48)
- Introducing commit: `f21336c`
- Related advisories: GHSA-jgxq-37fm-g7jw, GHSA-gjpw-5766-w6v6, GHSA-fjxh-q65r-m5g4, GHSA-7p6f-hpxw-88gc
