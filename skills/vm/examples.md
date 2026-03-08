# lyceum-vm Examples

## Check available hardware

```bash
lyceum vm availability
```

**Output:**
```
PROFILE    GPU           VRAM    RAM     $/hr    AVAILABLE
cpu        None          --      16 GB   $0.05   yes
gpu        NVIDIA T4     16 GB   4 GB    $0.35   yes
a100       NVIDIA A100   40 GB   200 GB  $2.10   yes
h100       NVIDIA H100   80 GB   180 GB  $3.50   yes
b200       NVIDIA B200   180 GB  184 GB  $6.80   yes
```

---

## Start an A100 VM

```bash
lyceum vm start \
  --hardware-profile a100 \
  --key "$(cat ~/.ssh/id_rsa.pub)"
```

**Output:**
```
VM provisioning... (can take up to 10 minutes)
VM ID: vm_abc123
Status: provisioning
IP: 1.2.3.4

Once running:
  ssh root@1.2.3.4
  Billing starts when status = running
```

---

## Connect via SSH

```bash
ssh root@1.2.3.4
```

---

## Check status and cost so far

```bash
lyceum vm status vm_abc123
```

**Output:**
```
VM ID:      vm_abc123
Profile:    a100
Status:     running
IP:         1.2.3.4
Uptime:     2h 14m
Cost so far: $4.69
```

---

## List all VMs

```bash
lyceum vm list
```

---

## Save work before terminating

From inside the VM:
```bash
# Copy model to persistent storage
cp /workspace/model.pt /lyceum/storage/models/my_model.pt
cp /workspace/config.json /lyceum/storage/models/config.json
```

Then download locally after termination:
```bash
lyceum storage download models/my_model.pt
```

---

## Terminate a VM

```bash
lyceum vm terminate vm_abc123
# Prompts for confirmation

lyceum vm terminate vm_abc123 --force
# No confirmation prompt
```

---

## Generate SSH key (first-time user)

```bash
ssh-keygen -t ed25519 -C "your@email.com"
# Accept defaults (Enter × 3)

# Show the public key to use with --key
cat ~/.ssh/id_ed25519.pub
```

---

## Full workflow: provision → work → save → terminate

```bash
# 1. Check availability and start VM
lyceum vm availability
lyceum vm start --hardware-profile a100 --key "$(cat ~/.ssh/id_ed25519.pub)"

# 2. Wait for running status, then SSH in
ssh root@<ip>

# 3. Do work (training, experiments, etc.)
# ...

# 4. Save results to persistent storage (inside the VM)
cp /workspace/model.pt /lyceum/storage/models/model.pt

# 5. Exit SSH and terminate
exit
lyceum vm terminate vm_abc123

# 6. Download results locally
lyceum storage download models/model.pt
```
