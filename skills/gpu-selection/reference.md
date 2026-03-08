# lyceum-gpu-selection CLI Reference

## lyceum gpu-selection run

Benchmark a Python script across all available GPU profiles.

```
lyceum gpu-selection run <script> [options] [-- script-args...]
```

### Arguments

| Argument | Description |
|---|---|
| `<script>` | Path to a Python `.py` file to benchmark |

### Options

| Flag | Default | Description |
|---|---|---|
| `--optimize <strategy>` | `balanced` | Optimization objective: `cost`, `speed`, or `util` |
| `--requirements <spec>` | — | Requirements file path or space-separated package string |
| `--timeout <seconds>` | 60 | Max time per sub-job (max 600s) |
| `-- <args...>` | — | Arguments passed through to the script |

### Optimization strategies

| Value | Description |
|---|---|
| `balanced` | Default. Balances cost, speed, and memory fit |
| `cost` | Cheapest GPU that fits the workload's memory requirements |
| `speed` | Fastest execution time, regardless of cost |
| `util` | Highest GPU utilization (most efficient memory usage) |

---

## lyceum gpu-selection status

Check the status of a running gpu-selection job.

```
lyceum gpu-selection status <execution_id> [options]
```

| Flag | Default | Description |
|---|---|---|
| `--optimize <strategy>` | `balanced` | Apply a different optimization strategy to existing results |

---

## Output breakdown

The command returns:

| Section | Description |
|---|---|
| **Memory breakdown** | Parameter count, weights, gradients, optimizer states, activations |
| **Compatible GPUs** | GPUs that fit the workload with their VRAM requirements |
| **Runtime prediction** | Estimated execution time per GPU |
| **Cost estimate** | Estimated cost per GPU run |
| **Recommendation** | Suggested GPU with a ready-to-copy run command |

### Example recommendation output

```
Recommended: A100 (40 GB)
  lyceum python run train.py --machine gpu.a100
```

---

## GPU reference

| GPU | VRAM | Best for |
|---|---|---|
| T4 | 16 GB | Dev, small models, prototyping |
| L40S | 48 GB | Medium models, inference |
| A100 (40 GB) | 40 GB | Training, large models |
| A100 (80 GB) | 80 GB | Large models, multi-GPU prep |
| H100 | 80 GB | Fastest training, LLMs |
| H200 | 141 GB | Largest models |

---

## Compatibility requirements

Works best with PyTorch or HuggingFace models that use:
- `nn.Module` subclasses
- `.to('cuda')` or `torch.device('cuda')`
- Standard training loops: `loss.backward()` + `optimizer.step()`

For benchmarking purposes, use a small epoch count (`--epochs 2`) to keep
sub-job runtime within the timeout.
