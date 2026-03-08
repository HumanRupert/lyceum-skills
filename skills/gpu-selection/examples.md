# lyceum-gpu-selection Examples

## Basic benchmark (balanced recommendation)

```bash
lyceum gpu-selection run train.py
```

**Output:**
```
Benchmarking train.py across all GPU profiles...

Memory breakdown:
  Parameters:       125M  (~500 MB)
  Gradients:        ~500 MB
  Optimizer states: ~1 GB
  Activations:      ~2 GB (estimated, batch_size=32)
  Total:            ~4 GB

Compatible GPUs:
  T4     (16 GB VRAM)  — fits  | ~12m runtime | $0.07
  A100   (40 GB VRAM)  — fits  |  ~4m runtime | $0.14
  H100   (80 GB VRAM)  — fits  |  ~2m runtime | $0.12

Recommendation (balanced): A100
  lyceum python run train.py --machine gpu.a100
```

---

## Optimize for cheapest GPU

```bash
lyceum gpu-selection run train.py --optimize cost
```

---

## Optimize for fastest execution

```bash
lyceum gpu-selection run train.py --optimize speed
```

---

## Optimize for highest GPU utilization

```bash
lyceum gpu-selection run train.py --optimize util
```

---

## With a requirements file

```bash
lyceum gpu-selection run train.py --requirements requirements.txt
```

---

## With inline requirements

```bash
lyceum gpu-selection run train.py --requirements "torch torchvision transformers"
```

---

## Pass script arguments (use short epoch count for benchmarking)

```bash
lyceum gpu-selection run train.py -- --epochs 2 --batch-size 32
```

---

## Custom timeout per sub-job

```bash
# Default timeout per sub-job is 60s. Max is 600s.
lyceum gpu-selection run train.py --timeout 120
```

---

## Check status of a running benchmark

```bash
# Start benchmark
lyceum gpu-selection run train.py

# If it takes a while, check status with the returned execution ID
lyceum gpu-selection status exec_abc123

# Apply a different optimization to existing results
lyceum gpu-selection status exec_abc123 --optimize cost
```

---

## Proactive suggestion workflow

When the user says "run train.py on GPU" without specifying a machine:

1. Suggest: "Before committing to a machine type, I can run `gpu-selection` to benchmark
   train.py across all GPUs and get a cost/speed/memory recommendation. Want me to do that?"

2. If yes:
   ```bash
   lyceum gpu-selection run train.py -- --epochs 2
   ```

3. Then run with the recommended machine:
   ```bash
   lyceum python run train.py --machine gpu.a100
   ```
