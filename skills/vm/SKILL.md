---
name: vm
description: >
  Provision and manage persistent SSH-accessible virtual machines on Lyceum Cloud.
  Use this skill when the user needs a long-running environment, full SSH access,
  a persistent workspace across sessions, or hardware beyond what notebook/docker
  timeouts allow. Triggers on: "start a VM", "spin up a machine", "SSH into a GPU",
  "persistent environment", "I need a B200", "provision a VM", "long-running job",
  or any request for a persistent remote machine on Lyceum. Always warn the user
  that VMs bill per second until explicitly terminated.
license: MIT
compatibility: Requires lyceum CLI. Install with: pip install lyceum-cli
metadata:
  openclaw:
    requires:
      bins:
        - lyceum
---

# Lyceum VM

Provision and manage persistent SSH-accessible VMs on Lyceum Cloud.

## BILLING WARNING

VMs bill per second of uptime from the moment they reach `running` status.
They do not stop automatically. **Always remind the user to terminate when done.**

## Typical workflow

```bash
lyceum vm availability                                      # check hardware + pricing
lyceum vm start --hardware-profile a100 --key "$(cat ~/.ssh/id_rsa.pub)"
ssh root@<ip-from-output>                                   # connect via SSH
lyceum vm status <vm_id>                                    # check cost so far
lyceum vm terminate <vm_id>                                 # stop billing
```

## Before terminating

**Data on the VM is wiped on termination.** Remind the user to save important files to
Lyceum storage before terminating:

```bash
cp my_model.pt /lyceum/storage/my_model.pt
```

Then use `/lyceum:storage` to download locally.

## VM vs other execution modes

| Mode | Persistent | SSH | Timeout | Best for |
|---|---|---|---|---|
| `lyceum python run` | No | No | None | Quick scripts |
| `lyceum docker run` | No | No | 300s default | Custom environments |
| `lyceum notebook launch` | No | No | 600s max | Interactive exploration |
| `lyceum vm start` | Yes | Yes | No limit | Long jobs, custom setup |

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
