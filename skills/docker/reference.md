# lyceum-docker CLI Reference

## lyceum docker run

Run a Docker container on Lyceum Cloud.

```
lyceum docker run <image> [options]
```

### Options

| Flag | Default | Description |
|---|---|---|
| `--machine <type>` | `cpu` | Hardware profile |
| `--command <cmd>` | — | Command to run inside the container |
| `--env <KEY=VALUE>` | — | Environment variable (repeatable) |
| `--timeout <seconds>` | 300 | Max execution time |
| `--file-name <name>` | — | Human-readable name for the execution |
| `--detach` | false | Return execution ID immediately; don't stream |
| `--callback <url>` | — | Webhook on completion (requires `--detach`) |
| `--registry-type <type>` | — | Registry auth type: `basic` or `aws` |
| `--registry-creds <json>` | — | Registry credentials as JSON string |

### Machine types

| Value | Hardware | VRAM |
|---|---|---|
| `cpu` | CPU, 4 vCPU, 16 GB RAM | — |
| `a100` | NVIDIA A100 | 40 GB |
| `h100` | NVIDIA H100 | 80 GB |

---

## lyceum docker logs

Stream logs for a detached execution.

```
lyceum docker logs <execution_id>
```

---

## lyceum docker registry-examples

Print all supported registry credential JSON formats.

```
lyceum docker registry-examples
```

---

## Private registry credential formats

### Basic auth (Docker Hub, GHCR, etc.)

```json
{"username": "user", "password": "pass"}
```

### AWS ECR

```json
{
  "access_key_id": "AKIA...",
  "secret_access_key": "...",
  "region": "us-east-1"
}
```

---

## Storage mount

The `/lyceum/storage/` path is available inside containers. Files written there
persist after the container exits and can be downloaded via the lyceum-storage skill.
