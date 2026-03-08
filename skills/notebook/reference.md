# lyceum-notebook CLI Reference

## lyceum notebook launch

Start a Jupyter notebook server on Lyceum Cloud.

```
lyceum notebook launch [options]
```

| Flag | Default | Description |
|---|---|---|
| `--machine <type>` | `cpu` | Hardware profile |
| `--image <image>` | `jupyter/base-notebook:latest` | Docker image to use for the notebook server |
| `--token <token>` | `lyceum` | Jupyter authentication token |
| `--timeout <seconds>` | 300 | Session timeout. Maximum is **600 seconds (10 minutes)** |

**Output:** A URL to open in the browser. The URL includes the token for authentication.

### Machine types

| Value | Hardware | When to use |
|---|---|---|
| `cpu` | CPU, 4 vCPU, 16 GB RAM | Data exploration, pandas, general prototyping |
| `a100` | NVIDIA A100 40GB | ML model prototyping with GPU |
| `h100` | NVIDIA H100 80GB | Large-model work with GPU |

### Session timeout limit

The maximum allowed timeout is **600 seconds (10 minutes)**. For longer sessions,
use the lyceum-vm skill to provision a persistent SSH-accessible VM with no timeout.

---

## lyceum notebook list

List all running notebook servers.

```
lyceum notebook list
```

**Output columns:** execution ID, machine type, status, notebook URL, time remaining.

---

## lyceum notebook stop

Stop a running notebook server.

```
lyceum notebook stop <execution_id>
```

| Argument | Description |
|---|---|
| `<execution_id>` | ID from `notebook list` or from the launch output |

---

## Common Jupyter images

| Image | Contents |
|---|---|
| `jupyter/base-notebook:latest` | Minimal Python environment |
| `jupyter/scipy-notebook:latest` | NumPy, SciPy, pandas, matplotlib, seaborn |
| `jupyter/datascience-notebook:latest` | Python + R + Julia data science stack |
| `jupyter/tensorflow-notebook:latest` | TensorFlow + Keras pre-installed |
| `jupyter/pytorch-notebook:latest` | PyTorch pre-installed |

---

## Storage mount

The `/lyceum/storage/` path is available inside notebooks. Use it to read uploaded
data and persist any output notebooks or results.
