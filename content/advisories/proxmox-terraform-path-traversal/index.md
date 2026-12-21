---
title: "Proxmox Terraform Provider – Path traversal permits arbitrary remote file write"
date: 2026-10-22
draft: false
weight: 7
project: "Proxmox Terraform Provider"
ghsa: "GHSA-j22r-7jmp-32cv"
cve: ""
severity: "High"
vector: "CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H"
cvss_version: "3.1"
disclosed: "2026-10-22"
status: "Published"
affected: "bpg/terraform-provider-proxmox <= 0.117.0"
patched: "0.118.0"
cwe: ["CWE-22"]
description: "source_raw.file_name and source_file.file_name are joined into a remote path without containment checks. Dots-dot segments escape the datastore directory in both the stream and SFTP upload paths."
tags: ["Proxmox", "Terraform", "Path Traversal", "File Write"]
---

## Summary

The `proxmox_virtual_environment_file` resource is vulnerable to path traversal through `source_raw.file_name` and `source_file.file_name`. An attacker who can influence `file_name` can use `..` path components to escape the intended remote datastore directory and cause the provider to write attacker-controlled content to an arbitrary path on the Proxmox node.

The traversal is present independently of shell command injection and is reachable through both the stream-upload and SFTP upload paths. The SFTP path does not invoke a shell, so fixing the previously reported command-injection issue alone does not prevent this arbitrary-file-write primitive.

## Technical details

The resource accepts a remote filename through both `source_raw.file_name` and `source_file.file_name`. The supplied filename is used to construct the destination path with:

```go
filepath.Join(remoteFileDir, fileName)
```

The result is not checked for containment within `remoteFileDir`. `filepath.Join()` normalizes `..` components but does not enforce that the result stays below the intended directory:

```text
remoteFileDir = /var/lib/vz/snippets
file_name     = ../../../../etc/cron.d/pwn
result        = /etc/cron.d/pwn
```

### Stream upload

In stream mode the resolved path is used by the remote upload command. Traversal occurs before command execution, so it is independent of the shell command-injection issue.

### SFTP upload

The same path is passed to the SFTP implementation. SFTP does not invoke a shell but also does not enforce containment. Replacing the shell-based upload or correctly escaping shell arguments would not remediate this vulnerability.

The relevant invariant — *a file uploaded through `proxmox_virtual_environment_file` must remain within the configured remote datastore directory* — is not enforced. This is CWE-22 path traversal / arbitrary file write, distinct from CWE-78 command injection.

## Proof of concept

```hcl
resource "proxmox_virtual_environment_file" "poc" {
  content_type = "snippets"
  datastore_id = "local"

  source_raw {
    data      = "PATH_TRAVERSAL_PROOF"
    file_name = "../../../../etc/cron.d/pwn"
  }
}
```

Verified against provider HEAD `6aced9843c0145c3229e06c72a701d3da0c2dbac` using unit tests against the real provider code paths and a local mocked SSH/SFTP server:

- `fileGetSourceFileName` passes the traversal payload through unchanged for both `source_raw` and `source_file`.
- Stream upload captured remote command: `/usr/bin/tee /etc/cron.d/pwn` — outside the datastore.
- Mocked SFTP server received a `Create` request for `/etc/cron.d/pwn` — traversal independently reachable without a shell.
- `filepath.Join("/var/lib/vz/snippets", "../../../../etc/cron.d/pwn")` → `/etc/cron.d/pwn`.

No live Proxmox host was required and no production infrastructure was modified.

## Impact

A Terraform configuration author who can influence `file_name` can write attacker-controlled content outside the intended datastore directory using the provider's existing SSH credentials. Consequences depend on the SSH account's privileges and the target path: overwriting files outside the datastore, modifying system or scheduled-task configuration, overwriting application configuration, and potential system compromise when a security-sensitive writable path is targeted.

The demonstrated primitive is arbitrary-path file write; root-level outcomes are not claimed as universally exploitable.

## Patches

Fixed in version **0.118.0**. Maintainer confirmation: the same patch covers both this report and the command-injection report — it rejects path separators and `..` before either upload path runs. The SFTP path has joined the name the same way since 0.4.0, so the affected range extends further back than 0.17.1.

## References

- [GHSA-j22r-7jmp-32cv](https://github.com/advisories/GHSA-j22r-7jmp-32cv)
- Provider: `bpg/terraform-provider-proxmox`
