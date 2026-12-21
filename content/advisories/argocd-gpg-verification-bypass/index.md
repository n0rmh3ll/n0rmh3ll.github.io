---
title: "Argo CD – Source integrity verification bypassed on cached Git file lookups"
date: 2026-11-20
draft: false
weight: 3
project: "Argo CD"
ghsa: "GHSA-6xxr-g943-3gh5"
cve: ""
severity: "Moderate"
vector: "CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:N/I:L/A:N"
cvss_version: "3.1"
disclosed: "2026-11-20"
status: "Draft"
affected: "github.com/argoproj/argo-cd/v3 >= 3.5.0, <= 3.6.2"
patched: "Patch proposed in private fork"
cwe: ["CWE-347", "CWE-863"]
description: "The repo-server checks its gitfiles cache before verifying source integrity, and the cache key omits the AppProject GPG policy. A permissive project can prime the shared cache so a strict project silently skips verification."
tags: ["Argo CD", "GPG", "Cache Poisoning", "Supply Chain"]
---

## Summary

Argo CD applies an AppProject source-integrity (GPG) policy to Git files used by ApplicationSet generators. The repo-server checks its `gitfiles` cache before performing that verification, and the cache key does not include the source-integrity policy. An actor who can create an ApplicationSet in a project without an integrity policy can prime the shared cache for a given repository/revision/glob; a subsequent request from a project with a strict GPG policy then silently skips verification and accepts unsigned content. Reproduced live on v3.6.2.

## Technical details

In `reposerver/repository/repository.go`:

- `GetGitFiles` returns from cache at `:3363-3368`; `GetGitDirectories` at `:3435-3440`.
- The real checks — `sourceintegrity.VerifyGit` then `AsError()` — run only on a cache miss at `:3382-3388` / `:3454-3460`.
- Cache keys (`reposerver/cache/cache.go:530-549`) are `gitfiles|repoURL|revision|pattern` and `gitdirs|repoURL|revision` — no source-integrity policy.
- Sibling paths handle policy changes correctly: the manifest cache key includes `q.GetSourceIntegrity()` (`repository.go:1079-1081`), and `GetRevisionMetadata` treats a policy change as a miss (`:2866-2877`).
- `applicationset/services/repo_service.go:77-90` passes the project's policy to `GetGitFiles` with no upstream enforcement; `applicationset/generators/git.go:93-110` resolves the policy from the ApplicationSet's project.
- The cache is Redis-backed and shared across repo-server replicas and restarts, so one prime affects all consumers.

## Proof of concept

1. Install a GPG public key in `argocd-gpg-keys-cm`. Create an unsigned Git repo with `params.json` (`{"name":"generated"}`) and register it globally.
2. AppProject `si-strict`: `sourceIntegrity.git.policies` matching the repo URL, `gpg.mode: head`, keys: `[<key id>]`. AppProject `si-none`: no policy.
3. ApplicationSet `si-strict-as` (project `si-strict`), generator `git.files` path `params.json`. With a cold cache (`redis-cli FLUSHALL`), reconcile:

   ```text
   error generating params from git: ... GIT/GPG: Failed verifying revision <sha> by ...: unsigned (key_id=)
   ```

4. Create ApplicationSet `si-none-as` (project `si-none`) with the same repo, revision and pattern — succeeds.
5. Recreate `si-strict-as`. It now succeeds: `All applications have been generated successfully`, with a repo-server log showing `GetGitFiles` returning in ~0.4 ms (cache hit) and no GPG verification.
6. Flush Redis and repeat step 3; the rejection returns. Differential reproduced twice.

## Impact

A source-integrity policy is a supply-chain control meant to ensure only signed commits from trusted keys are used as ApplicationSet template parameters. The bypass lets unsigned repository content be consumed under a strict policy, defeating that control and potentially injecting attacker-chosen values into generated Applications.

**Weaknesses:** CWE-347 (Improper Verification of Cryptographic Signature), CWE-863 (Incorrect Authorization).

## Status

Disclosure is in progress. A patch was proposed in the private fork:

> `fix(appset): key cached git files and directories on source integrity`

Credit: reported by `n0rmh3ll` and `rumstead`; accepted by `crenshaw-dev`.

## References

- [GHSA-6xxr-g943-3gh5](https://github.com/advisories/GHSA-6xxr-g943-3gh5)
- Private fork: `argoproj/argo-cd-ghsa-6xxr-g943-3gh5`
