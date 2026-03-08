---
name: python
description: >
  Execute Python scripts or inline code on Lyceum Cloud CPU or GPU infrastructure.
  Use this skill whenever the user wants to run a Python file remotely, train an ML
  model, run data analysis, or execute any Python code on cloud hardware. Triggers on:
  "run it", "run this script", "execute this", "train the model", "run the analysis",
  "run on GPU", "run on A100", "run on CPU", or any request to execute Python code on
  Lyceum. This is the primary skill for vibecoding workflows.
license: MIT
compatibility: Requires lyceum CLI. Install with: pip install lyceum-cli
metadata:
  openclaw:
    requires:
      bins:
        - lyceum
---

# Lyceum Python

Run Python scripts or inline code on Lyceum Cloud.

## Basic usage

```bash
# Run a file
lyceum python run script.py

# Run inline code
lyceum python run "print('hello from the cloud')"

# Run on GPU
lyceum python run train.py --machine gpu.a100

# Pass arguments to your script
lyceum python run train.py -- --epochs 100 --batch-size 32
```

## Machine types

| Flag | Hardware | When to use |
|---|---|---|
| `--machine cpu` | CPU (default) | Data analysis, preprocessing, testing |
| `--machine gpu` | NVIDIA T4 | Light GPU work, prototyping |
| `--machine gpu.a100` | NVIDIA A100 40GB | ML training, large models |
| `--machine gpu.h100` | NVIDIA H100 80GB | Fastest training, large LLMs |

Do not guess. If the user has not specified a machine type and the workload is
GPU-bound, ask — or suggest running `lyceum gpu-selection` first (see the
/lyceum:gpu-selection).

## Script in conversation (not a file)

```bash
cat > /tmp/lyceum_run.py << 'PYEOF'
<paste script content here>
PYEOF
lyceum python run /tmp/lyceum_run.py --machine <type>
```

## After execution

- Dump the full stdout/stderr output verbatim
- If the script saved files to `/lyceum/storage/`, run `lyceum storage ls` and
  tell the user what is available to download (use `/lyceum:storage`)

## Error handling

**ModuleNotFoundError:** Identify the missing package, add it to requirements, re-run.

**Script exception:** Paste the full traceback. Do not silently fix and re-run. Show
the error and ask the user what they want to do.

**Auth error:** Run `lyceum auth status` and re-authenticate (/lyceum:auth).

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
