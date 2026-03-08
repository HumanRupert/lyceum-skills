---
name: docker
description: >
  Run Docker containers on Lyceum Cloud. Use this skill when the user wants to run
  a specific Docker image, needs a custom environment (specific CUDA version, system
  packages, pre-built image), has a Dockerfile-based project, needs environment
  variables injected, wants to run a long job in the background, or needs private
  registry authentication. Triggers on: "run this Docker image", "run with CUDA",
  "run in a container", "use this Docker image", "run in background", "detach",
  "private registry", or any mention of a Docker image on Lyceum.
license: MIT
compatibility: Requires lyceum CLI. Install with: pip install lyceum-cli
metadata:
  openclaw:
    requires:
      bins:
        - lyceum
---

# Lyceum Docker

Run Docker containers on Lyceum Cloud.

## Basic usage

```bash
# Run with a command
lyceum docker run python:3.11 --command "python -c 'print(1+1)'"

# Run on GPU with PyTorch image
lyceum docker run pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime \
  --machine a100 \
  --command "python /lyceum/storage/train.py"

# Run with environment variables
lyceum docker run myimage \
  --env API_KEY=secret \
  --env MODEL_PATH=/lyceum/storage/model.pt

# Custom timeout (default 300s — always increase for training)
lyceum docker run myimage --timeout 3600
```

## Machine types

| Flag | Hardware |
|---|---|
| `--machine cpu` | CPU, 4 vCPU, 16 GB RAM (default) |
| `--machine a100` | NVIDIA A100 |
| `--machine h100` | NVIDIA H100 |

## When to use Docker vs /lyceum:python

Use Docker when: user has a specific base image, specific CUDA/cuDNN version is
required, complex system-level dependencies, or user already has a Dockerfile.

Use Python (`/lyceum:python`) when: simple Python script with pip-installable
dependencies and no custom environment needed.

## After execution

- Dump the full output verbatim
- If files were written to `/lyceum/storage/`, offer to download them (/lyceum:storage)

## Error handling

**Timeout:** Default 300s. For ML training always use `--timeout 3600` or higher.

**Image pull failure:** Check image name/tag. If private, verify registry credentials.

**Auth error:** Use /lyceum:auth to re-authenticate.

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
