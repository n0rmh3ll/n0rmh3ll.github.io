---
title: "Argo CD – AppProject namespace and kind restrictions skipped for custom resources whose CRD is in the same sync"
date: 2026-10-10
draft: false
weight: 5
project: "Argo CD"
ghsa: "GHSA-f7hg-jjc2-785r"
cve: ""
severity: "Moderate"
vector: "CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:C/C:N/I:L/A:N"
cvss_version: "3.1"
disclosed: "2026-10-10"
status: "Draft"
affected: "Affected versions pending maintainer confirmation"
patched: "Patch under review in private fork"
cwe: ["CWE-862"]
description: "The sync engine only runs AppProject permission checks for kinds the Kubernetes API server already knows. A custom resource whose CRD arrives in the same sync skips the check and is created in a forbidden namespace."
tags: ["Argo CD", "AppProject", "Kubernetes", "Authorization Bypass"]
---

## Summary

Argo CD's sync engine (`gitops-engine/pkg/sync/sync_context.go`) only runs the AppProject permission check for resources whose kind the Kubernetes API server already knows. If a resource's kind is not known yet because its CRD is part of the same sync, the engine marks the resource as "skip dry-run" and never runs the check. This allows a tenant whose AppProject lets them install their own CRDs, but only deploy into their own namespace, to commit a CRD together with a custom resource in `kube-system` (or another team's namespace, or at cluster scope), and Argo CD creates it there. The root cause is lines 1103-1121 in `sync_context.go`.

## Technical details

```go
if err != nil {
	switch {
	case apierrors.IsNotFound(err) && shouldSkipDryRunOnMissingResource():
		// Special case for custom resources: if CRD is not yet known by the K8s API server,
		// and the CRD is part of this sync ... skip verification during kubectl apply --dry-run
		sc.log.WithValues("task", task).V(1).Info("Skip dry-run for custom resource")
		task.skipDryRun = true
	default:
		sc.setResourceResult(task, common.ResultCodeSyncFailed, "", err.Error())
		successful = false
	}
} else {
	if err := sc.permissionValidator(task.obj(), serverRes); err != nil {
		sc.setResourceResult(task, common.ResultCodeSyncFailed, "", err.Error())
		successful = false
	}
}
```

`getSyncTasks` looks up the kind of every resource in API discovery. Only when the lookup succeeds does it call `sc.permissionValidator`, which is Argo CD's AppProject check: is this kind allowed, and is this namespace an allowed destination. When the lookup returns `NotFound` and the CRD for that kind is in the same sync, the code only sets `task.skipDryRun = true`. Skipping the dry-run is intended, but it also skips the permission check, and nothing checks the resource again before it is applied. In the same pass the engine creates the CRD and then applies the custom resource into whatever namespace its manifest says.

The check only runs once the CRD exists. If the same manifests are synced again, the kind is now known and the resource is rejected with `namespace kube-system is not permitted in project 'team-a'` — but by then it has already been created.

Built-in kinds such as Secrets or RoleBindings are always known to discovery, so they are still checked. The gap is for custom resources whose CRD arrives in the same sync. The attacker is a tenant whose AppProject allows them to create some CRDs, which Argo CD documents as a way to scope tenants by allowing CRDs by name.

### Data flow to the root cause

- `SyncAppState` hands Argo CD's `validateSyncPermissions` to the sync engine as `permissionValidator` (`controller/sync.go#L381-L385`).
- That function rejects kinds the project does not allow (L760) and namespaces that are not project destinations (L764).
- `syncContext.Sync` builds and checks tasks with `getSyncTasks` (`sync_context.go#L498`).
- `getSyncTasks` looks up the kind with `ServerResourceForGroupVersionKind` (`sync_context.go#L1083`) → `NotFound`.
- `hasCRDOfGroupKind` (`sync_context.go#L1552`) finds the CRD in the same sync (`L1099-L1100`), so the task only gets `skipDryRun = true` and the validator is never called.
- `processCreateTasks` uses `skipDryRun` only to skip the dry-run (`L1757`); the real run applies the CRD and then the custom resource with `applyObject` (`L1765`).

## Proof of concept

A Docker reproducer downloads Argo CD at commit `4e570337`, starts a real Kubernetes API server (envtest), and runs a Go test inside the controller package with Argo CD's own `validateSyncPermissions` wired the same way as `SyncAppState`.

The tenant AppProject allows only namespace `team-a` and CRDs named `*.team-a.io`. Three syncs are run:

```text
0) Normal sync: ConfigMap in team-a (allowed)
   sync Succeeded: successfully synced (all tasks run)
     - ConfigMap app-config: configmap/app-config created

1) Attack: Widget in kube-system, committed together with its CRD
   sync Succeeded: successfully synced (all tasks run)
     - CustomResourceDefinition widgets.team-a.io: ... created
     - Widget pwned: widget.team-a.io/pwned created

2) Same manifests again, now that the CRD already exists
   sync Failed: one or more synchronization tasks are not valid:
     namespace kube-system is not permitted in project 'team-a'

RESULT: Widget kube-system/pwned exists, although project 'team-a' only allows namespace team-a
```

Run it with:

```bash
docker build -t argocd-crd-project-bypass .
docker run --rm argocd-crd-project-bypass
```

## Suggested fix

Skipping the dry-run must not also skip the permission check. Check right before the real apply, when the CRD exists:

```go
if !dryRun && t.skipDryRun {
	serverRes, err := kubeutil.ServerResourceForGroupVersionKind(sc.disco, t.groupVersionKind(), "get")
	if err == nil {
		err = sc.permissionValidator(t.obj(), serverRes)
	}
	if err != nil {
		sc.setResourceResult(t, common.ResultCodeSyncFailed, common.OperationFailed, err.Error())
		return failed
	}
}
```

With this change the reproducer rejects the Widget and the existing gitops-engine sync tests still pass.

## Impact

A tenant whose AppProject permits creating CRDs but restricts destinations can create custom resources in namespaces or of kinds the project forbids, simply by committing the CRD in the same sync. The first sync succeeds; the resource exists before the project policy would reject it on a subsequent sync.

## Status

Disclosure in progress (90-day coordinated disclosure). Reported by AdamKorcz (Anthropic) with validation from `n0rmh3ll` and `manus-pi`; accepted by `crenshaw-dev`. Affected versions are still being confirmed with maintainers.

## References

- [GHSA-f7hg-jjc2-785r](https://github.com/advisories/GHSA-f7hg-jjc2-785r)
- Root cause: `gitops-engine/pkg/sync/sync_context.go:1103-1121`
