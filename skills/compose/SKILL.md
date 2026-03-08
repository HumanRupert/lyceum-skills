---
name: compose
description: >
  Run Docker Compose multi-container applications on Lyceum Cloud. Use this skill
  when the user has a docker-compose.yml and wants to run a multi-service stack
  remotely: ML training pipelines with separate services, web app + database combos,
  worker + queue + cache setups, or any multi-container workload. Triggers on:
  "run my docker-compose", "run the compose file", "multi-container", "run my stack",
  or any mention of docker-compose.yml on Lyceum.
license: MIT
compatibility: Requires lyceum CLI. Install with: pip install lyceum-cli
metadata:
  openclaw:
    requires:
      bins:
        - lyceum
---

# Lyceum Compose

Run Docker Compose applications on Lyceum Cloud.

## Basic usage

```bash
# Run a compose file (streams output in real-time)
lyceum compose run docker-compose.yml

# Specify machine type
lyceum compose run docker-compose.yml --machine a100

# Increase timeout for long jobs (default 300s)
lyceum compose run docker-compose.yml --machine a100 --timeout 3600

# Name the execution
lyceum compose run docker-compose.yml --file-name "training-pipeline-v2"
```

## Machine types and resource planning

All containers in a compose file share one machine. If any service needs a GPU,
the whole compose must use a GPU machine type.

| Machine | vCPU | RAM | Use when |
|---|---|---|---|
| `cpu` | 4 | 16 GB | Dev, lightweight stacks, no GPU |
| `a100` | 8 | 64 GB | Any GPU-needing service in the stack |
| `h100` | 8 | 80 GB | High-performance GPU workloads |

## After execution

- Dump the full output verbatim (logs from all services are interleaved with service name prefixes)
- If files were written to `/lyceum/storage/`, offer to download them (/lyceum:storage)

## Troubleshooting

**Services starting before dependencies are ready:** Add `depends_on` with `healthcheck` conditions.

**Out of memory:** Add resource limits in the compose file under `deploy.resources.limits`, or upgrade machine type.

**Timeout:** Increase with `--timeout`. For overnight training, use `--timeout 86400`.

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
