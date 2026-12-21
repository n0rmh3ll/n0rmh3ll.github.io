---
title: "Proxmox Terraform Provider – Command injection via unquoted file name in stream upload"
date: 2026-10-22
draft: false
weight: 8
project: "Proxmox Terraform Provider"
ghsa: "GHSA-h697-4g42-2hwh"
cve: ""
severity: "High"
vector: "CVSS:3.1/AV:N/AC:L/PR:L/UI:N/S:U/C:H/I:H/A:H"
cvss_version: "3.1"
disclosed: "2026-10-22"
status: "Published"
affected: "bpg/terraform-provider-proxmox <= 0.117.0"
patched: "0.118.0"
cwe: ["CWE-78"]
description: "The default stream upload builds a /bin/bash -c command with an unquoted attacker-controlled file_name, allowing arbitrary command execution on the Proxmox node through the provider's SSH connection."
tags: ["Proxmox", "Terraform", "Command Injection", "RCE"]
---

## Summary

A command injection vulnerability exists in the Proxmox Terraform Provider's default stream upload implementation. A Terraform configuration author who can control the `file_name` attribute of the `proxmox_virtual_environment_file` resource can inject shell metacharacters into the remote upload command executed on the Proxmox node.

Because the provider constructs a `/bin/bash -c` command using the attacker-controlled filename without shell quoting, an attacker can execute arbitrary commands in the SSH user's context on the Proxmox hypervisor. If the configured SSH user is root, or has passwordless sudo and the provider's sudo mechanism is usable, this can result in root-level command execution.

## Technical details

### Flow

```text
Terraform configuration
  -> source_raw.file_name / source_file.file_name
  -> fileGetSourceFileName()
  -> request.FileName
  -> NodeStreamUpload()
  -> remoteFilePath := filepath.Join(datastore.Path, filename)
  -> uploadFile()
  -> shell command construction
  -> /bin/bash -c
  -> SSH execution on the Proxmox node
```

The command construction is effectively:

```go
script := fmt.Sprintf(`%s%s; try_sudo /usr/bin/tee %s`, sudoEnv, TrySudo, remoteFilePath)

cmd := fmt.Sprintf(`/bin/bash -c '%s'`, strings.ReplaceAll(script, `'`, `'"'"'`))
```

`filepath.Join()` does not provide shell escaping. Characters such as `;`, `$()`, backticks, `&&`, `||`, and redirections remain meaningful to the shell. The outer single-quote handling does not make the filename safe because the generated shell program is subsequently interpreted by `/bin/bash -c`.

### Security boundary and execution context

A Terraform configuration author must not be able to transform a file upload into arbitrary command execution on the Proxmox hypervisor. The provider violates this because Terraform-controlled filename data becomes part of an executable shell program.

The injected command runs in the SSH user's context configured for the provider. With a privileged account such as root, execution is root-level; with an unprivileged account with passwordless sudo and the provider's sudo mechanism, it can potentially be elevated. The attacker does not need direct SSH access — the provider's configured credentials perform the execution.

### Additional affected path: VM disk import via `file_id`

The same pattern exists in the VM custom disk import flow. When a `disk` block on `proxmox_virtual_environment_vm` sets `file_id`, the provider runs a shell script over SSH assigning `file_id=<value>`, `datastore_id_target=<value>`, and `disk_options=<encoded options, including serial>` as unquoted shell variables, then passes them to `pvesm path` and `qm disk import`.

The `file_id` validator only requires `datastore:[content/]<anything>`, so `local:iso/a.img; touch /tmp/x` passes validation and the trailing command runs as the SSH user. `serial` is only length-checked and interpolated the same way. This path was introduced in v0.13.0, earlier than the `file_name` stream upload path (v0.48.0). Both are fixed together.

## Proof of concept

```hcl
file_name = "foo; echo INJECTION_PROOF > /tmp/proxmox-provider-injection-proof"
```

The provider constructs a command equivalent to:

```bash
/bin/bash -c '... /usr/bin/tee /var/lib/vz/dump/foo; echo INJECTION_PROOF > /tmp/proxmox-provider-injection-proof'
```

The shell interprets the `tee` and the injected `echo` as two separate commands.

Observed result during local verification: the intended `tee` failed because the test destination did not exist, but the injected command still executed and created:

```text
/tmp/proxmox-provider-injection-proof
```

The same path was tested with `;`, `$()`, and backticks; `filepath.Join()` preserved all of them, confirming no shell escaping.

## Impact

A Terraform configuration author can execute arbitrary commands on the Proxmox hypervisor through the provider's existing SSH connection: modification or deletion of files, access to credentials and secrets available to the SSH user, modification of Proxmox configuration, compromise of VMs and workloads accessible from the hypervisor, and potential privilege escalation to root with a root SSH or passwordless-sudo configuration.

The attacker does not need independent SSH credentials. Practical severity depends on the SSH account's privileges and the workflow's trust model.

## Patches

Fixed in version **0.118.0**. The maintainer confirmed the same unquoted interpolation in the VM disk import script (`disk.file_id` and `disk.serial`) and included it in the same patch. The affected range is wider than initially reported and was updated accordingly.

## References

- [GHSA-h697-4g42-2hwh](https://github.com/advisories/GHSA-h697-4g42-2hwh)
- Provider: `bpg/terraform-provider-proxmox`
