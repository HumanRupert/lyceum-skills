# lyceum-compose CLI Reference

## lyceum compose run

Run a Docker Compose file on Lyceum Cloud.

```
lyceum compose run <compose-file> [options]
```

### Arguments

| Argument | Description |
|---|---|
| `<compose-file>` | Path to `docker-compose.yml` or any compose-format YAML file |

### Options

| Flag | Default | Description |
|---|---|---|
| `--machine <type>` | `cpu` | Hardware profile for the execution host |
| `--timeout <seconds>` | 300 | Max execution time in seconds |
| `--file-name <name>` | — | Human-readable label for the execution |
| `--detach` | false | Return execution ID immediately; don't stream output |
| `--callback <url>` | — | Webhook URL to POST to on completion (requires `--detach`) |
| `--registry-type <type>` | — | Registry auth type: `basic` or `aws` |
| `--registry-creds <json>` | — | Registry credentials as JSON string |

### Machine types

| Value | vCPU | RAM | VRAM | Notes |
|---|---|---|---|---|
| `cpu` | 4 | 16 GB | — | No GPU; lightweight or CPU-only stacks |
| `a100` | 8 | 64 GB | 40 GB | Any stack with a GPU-needing service |
| `h100` | 8 | 80 GB | 80 GB | High-performance GPU workloads |

All containers share one machine. If any single service requires a GPU, select a
GPU machine type for the entire compose execution.

---

## lyceum compose logs

Stream logs for a detached compose execution.

```
lyceum compose logs <execution_id>
```

---

## Private registry authentication

### Basic auth

```bash
lyceum compose run docker-compose.yml \
  --registry-type basic \
  --registry-creds '{"username": "user", "password": "pass"}'
```

### AWS ECR

```bash
lyceum compose run docker-compose.yml \
  --registry-type aws \
  --registry-creds '{"access_key_id": "AKIA...", "secret_access_key": "...", "region": "us-east-1"}'
```

---

## compose file: GPU device reservation

To use GPU inside a service, declare the device reservation:

```yaml
services:
  trainer:
    image: pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime
    command: python /lyceum/storage/train.py
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
```

Then run with `--machine a100` or `--machine h100`.

---

## compose file: service dependencies with health checks

```yaml
services:
  app:
    image: myapp:latest
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=secret
    healthcheck:
      test: ["CMD", "pg_isready"]
      interval: 10s
      retries: 5
```

---

## Storage mount

`/lyceum/storage/` is available inside every container. Files written there persist
after the compose run finishes and can be downloaded via the lyceum-storage skill.
