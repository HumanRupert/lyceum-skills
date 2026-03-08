---
name: gpu-selection
description: >
  Analyze a Python script across all available Lyceum GPUs to find the optimal
  hardware based on memory requirements, runtime, and cost. Use this skill when
  the user asks which GPU to use, is unsure about machine type, is running a
  training job for the first time, or wants to optimize for cost or speed.
  Triggers on: "which GPU should I use", "what machine do I need", "help me pick
  a GPU", "optimize my GPU choice", "benchmark this", or any time the user is
  uncertain about machine type before running a training job. Proactively suggest
  this before a first training run if no machine type has been specified.
license: MIT
compatibility: Requires lyceum CLI. Install with: pip install lyceum-cli
metadata:
  openclaw:
    requires:
      bins:
        - lyceum
---

# Lyceum GPU Selection

Benchmark your code across all available GPUs and get a recommendation.

## How it works

Submits your script to run on all GPU profiles available on your account
simultaneously, then analyzes memory usage, runtime, and cost to recommend
the best fit.

## Basic usage

```bash
lyceum gpu-selection run train.py                    # balanced recommendation
lyceum gpu-selection run train.py --optimize cost    # cheapest GPU that fits
lyceum gpu-selection run train.py --optimize speed   # fastest execution
lyceum gpu-selection run train.py --optimize util    # highest GPU utilization
```

## Output

Returns: memory breakdown, compatible GPU list, runtime prediction, cost estimate,
and a ready-to-run recommended command.

## When to suggest proactively

Suggest before the user commits to a machine type when:
- It is their first training run
- They ask "which GPU should I use?"
- The script has a non-trivial model and no `--machine` was specified
- They want to minimize cost on a repeated job

For short scripts or well-known model sizes, skip it and use common sense defaults
(`a100` for most training, `cpu` for data analysis).

## Requirements

Works best with PyTorch or HuggingFace models using `nn.Module`, `.to('cuda')`,
and standard training loops with `loss.backward()` and `optimizer.step()`.

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
