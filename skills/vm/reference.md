# lyceum-vm CLI Reference

## lyceum vm availability

List available hardware profiles and current pricing.

```
lyceum vm availability
```

**Output:** hardware profile names, GPU specs, VRAM, RAM, hourly rate, availability status.

---

## lyceum vm start

Provision a new VM.

```
lyceum vm start [options]
```

| Flag | Required | Description |
|---|---|---|
| `--hardware-profile <profile>` | Yes | Hardware type (see profiles below) |
| `--key <public-key>` | Yes | SSH public key string to authorize for root access |

**Note:** Provisioning can take up to 10 minutes. After it reaches `running` status,
billing starts and SSH becomes available.

### Hardware profiles

| Profile | GPU | VRAM | RAM | Use when |
|---|---|---|---|---|
| `cpu` | None | — | 16 GB | No GPU needed, persistent env |
| `gpu` | NVIDIA T4 | 16 GB | 4 GB | Light GPU, prototyping |
| `a100` | NVIDIA A100 | 40 GB | 200 GB | Training, large models |
| `h100` | NVIDIA H100 | 80 GB | 180 GB | Fastest training, LLMs |
| `b200` | NVIDIA B200 | 180 GB | 184 GB | Largest models, bleeding edge |

---

## lyceum vm list

List all your VMs.

```
lyceum vm list
```

**Output columns:** VM ID, hardware profile, status, IP address, uptime, estimated cost so far.

---

## lyceum vm status

Get detailed status and cost for a specific VM.

```
lyceum vm status <vm_id>
```

---

## lyceum vm terminate

Permanently terminate a VM and stop billing.

```
lyceum vm terminate <vm_id> [options]
```

| Flag | Default | Description |
|---|---|---|
| `--force` | false | Skip confirmation prompt |

**Warning:** All data on the VM is permanently deleted on termination. Save important
files to `/lyceum/storage/` before terminating.

---

## SSH access

After a VM reaches `running` status, connect with:

```bash
ssh root@<ip-from-start-output>
```

The `/lyceum/storage/` mount is available inside the VM.

---

## SSH key setup

If the user doesn't have an SSH key:

```bash
ssh-keygen -t ed25519 -C "your_email@example.com"
cat ~/.ssh/id_ed25519.pub   # copy this to use with --key
```

Common key locations:
- `~/.ssh/id_rsa.pub`
- `~/.ssh/id_ed25519.pub`
