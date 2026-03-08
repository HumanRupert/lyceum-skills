# lyceum-workloads CLI Reference

## lyceum workloads list

Show currently running executions.

```
lyceum workloads list [options]
```

| Flag | Default | Description |
|---|---|---|
| `--limit <n>` | 10 | Maximum number of results to show |

**Output columns:** execution ID, type (python/docker/compose), machine profile, status, elapsed time.

**Statuses:** `running`, `pending`, `completed`, `failed`, `aborted`

---

## lyceum workloads abort

Stop a running execution.

```
lyceum workloads abort <execution_id>
```

| Argument | Description |
|---|---|
| `<execution_id>` | ID from `workloads list` or from a `--detach` run command |

Aborted executions stop billing immediately. Any files already written to
`/lyceum/storage/` are preserved.

---

## lyceum workloads history

View past executions.

```
lyceum workloads history [options]
```

| Flag | Default | Description |
|---|---|---|
| `--limit <n>` | 10 | Maximum number of results to show |

**Output columns:** execution ID, type, machine, status, start time, duration, cost.

Use this to:
- Find execution IDs for retrieving logs from past runs
- Review billing history
- Audit what was run and when
