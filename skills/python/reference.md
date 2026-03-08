# lyceum-python CLI Reference

## lyceum python run

Run a Python script or inline code on Lyceum Cloud.

```
lyceum python run <script-or-code> [options] [-- script-args...]
```

### Arguments

| Argument | Description |
|---|---|
| `<script-or-code>` | Path to a `.py` file, or a quoted inline Python string |

### Options

| Flag | Default | Description |
|---|---|---|
| `--machine <type>` | `cpu` | Hardware profile (see Machine types below) |
| `--requirements <spec>` | — | Requirements file path or space-separated package string |
| `--import <module>` | — | Pre-import a module (repeatable) |
| `--timeout <seconds>` | 300 | Max execution time in seconds |
| `--file-name <name>` | — | Human-readable name for the execution |
| `--detach` | false | Return immediately with execution ID; don't stream output |
| `--callback <url>` | — | Webhook URL to notify on completion (requires `--detach`) |
| `--debug` | false | Enable verbose/debug output |
| `-- <args...>` | — | Arguments passed through to the script |

### Machine types

| Value | Hardware | VRAM | When to use |
|---|---|---|---|
| `cpu` | CPU, 4 vCPU, 16 GB RAM | — | Data analysis, preprocessing, light work |
| `gpu` | NVIDIA T4 | 16 GB | Light GPU work, prototyping |
| `gpu.a100` | NVIDIA A100 | 40 GB | ML training, medium-large models |
| `gpu.h100` | NVIDIA H100 | 80 GB | Fastest training, large LLMs |

---

## lyceum python config

Manage per-project workspace config so flags don't need to be repeated.

### lyceum python config init

```
lyceum python config init [--requirements <spec>] [--machine <type>]
```

Creates a `lyceum.json` in the current directory. After init, `lyceum python run script.py`
uses the saved defaults.

### lyceum python config show

```
lyceum python config show
```

Prints the current workspace config.

---

## lyceum python logs

Stream or retrieve logs for a detached execution.

```
lyceum python logs <execution_id>
```

---

## Storage path in scripts

Scripts access cloud storage via the `/lyceum/storage/` mount:

```python
# Reading input uploaded via lyceum-storage
df = pd.read_csv('/lyceum/storage/data/sales.csv')

# Writing output (persists after execution)
model.save('/lyceum/storage/models/trained_model.pt')
results.to_csv('/lyceum/storage/results/output.csv')
```
