# lyceum-workloads Examples

## Check what is currently running

```bash
lyceum workloads list
```

**Output:**
```
ID             TYPE     MACHINE    STATUS    ELAPSED
exec_abc123    python   gpu.a100   running   14m 32s
exec_def456    docker   cpu        running    2m 10s
```

---

## Show more running jobs

```bash
lyceum workloads list --limit 50
```

---

## Abort a specific job

```bash
lyceum workloads abort exec_abc123
```

**Output:**
```
Execution exec_abc123 aborted successfully.
```

---

## Abort when you don't have the execution ID

```bash
# 1. List to find it
lyceum workloads list

# 2. Abort by ID
lyceum workloads abort exec_abc123
```

---

## View recent execution history

```bash
lyceum workloads history
```

**Output:**
```
ID             TYPE     MACHINE    STATUS      STARTED          DURATION  COST
exec_abc123    python   gpu.a100   aborted     2024-03-02 14:00  14m 32s  $0.43
exec_xyz789    docker   a100       completed   2024-03-02 10:00   1h 02m  $1.86
exec_mno321    python   cpu        failed      2024-03-01 18:30   0m 12s  $0.00
```

---

## Get more history

```bash
lyceum workloads history --limit 50
```

---

## Find an old execution to retrieve its logs

```bash
# 1. Find the execution ID in history
lyceum workloads history --limit 50

# 2. Stream logs for that execution (using the docker logs command)
lyceum docker logs exec_xyz789
# or
lyceum python logs exec_xyz789
```

---

## Typical monitoring workflow during a long training run

```bash
# Start training in background
lyceum python run train.py --machine gpu.a100 --detach --timeout 7200
# execution_id = exec_abc123

# Check that it's running
lyceum workloads list

# 20 minutes later: check again
lyceum workloads list

# If something looks wrong, abort
lyceum workloads abort exec_abc123

# Review full history afterward
lyceum workloads history
```
