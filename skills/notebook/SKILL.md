---
name: notebook
description: >
  Launch and manage Jupyter notebook servers on Lyceum Cloud. Use this skill when
  the user wants an interactive environment to explore data, prototype models, or
  iterate on code in a notebook. Triggers on: "launch a notebook", "open Jupyter",
  "interactive session", "I want to explore", "notebook on GPU", "start a Jupyter
  server", or any request for an interactive Jupyter environment on Lyceum.
license: MIT
compatibility: Requires lyceum CLI. Install with: pip install lyceum-cli
metadata:
  openclaw:
    requires:
      bins:
        - lyceum
---

# Lyceum Notebook

Launch and manage Jupyter notebook servers on Lyceum Cloud.

## Launch a notebook

```bash
lyceum notebook launch                              # CPU (default)
lyceum notebook launch --machine a100              # GPU notebook
lyceum notebook launch --image jupyter/scipy-notebook:latest
```

After launch, the command outputs a URL. Give it to the user directly so they
can open it in their browser.

## Important constraint: 10-minute max

The maximum session timeout is **600 seconds (10 minutes)**. Surface this
proactively when launching. If the user needs a longer interactive session,
suggest a persistent VM (`/lyceum:vm`), which supports full SSH access with
no session timeout.

## Common Jupyter images

| Image | Best for |
|---|---|
| `jupyter/base-notebook:latest` | Basic Python (default) |
| `jupyter/scipy-notebook:latest` | Scientific computing, pandas, matplotlib |
| `jupyter/datascience-notebook:latest` | Data science with R and Julia |
| `jupyter/tensorflow-notebook:latest` | TensorFlow pre-installed |

## After the session

If the user saved notebooks or data to `/lyceum/storage/` during the session,
offer to download them using the /lyceum:storage.

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
