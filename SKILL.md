---
name: lyceum
description: Run Python scripts, Docker containers, Jupyter notebooks, and ML inference on GPU/CPU cloud infrastructure via Lyceum Cloud. Use this skill whenever the user wants to execute code remotely, train ML models, run GPU workloads, deploy HuggingFace models, launch Jupyter notebooks, provision VMs, or manage cloud storage. Trigger on any mention of: GPU, A100, training, inference, remote execution, Lyceum, cloud compute, Docker on cloud, notebook server, or "run this on a machine". Also trigger when the user pastes a script and says "run this" without specifying local execution.
---

# Lyceum Cloud Skill

Run Python, Docker, and ML workloads on cloud GPU/CPU infrastructure via the `lyceum` CLI.

## Prerequisites

```bash
pip install lyceum-cli
export LYCEUM_API_KEY=lk_xxxxxxxxxxxxxxxx  # from dashboard.lyceum.technology
```

If the CLI is missing, tell Q: "lyceum-cli is not installed. Run `pip install lyceum-cli` and set `LYCEUM_API_KEY`."

---

## Subskills

Each command has its own subfolder with detailed usage, options, and examples. **Read the relevant subfolder before executing any command.**

| Subfolder | What it covers |
|---|---|
| `auth/` | Authentication, API key setup, credential management |
| `python/` | Running Python scripts on CPU or GPU |
| `docker/` | Running Docker containers on Lyceum Cloud |
| `compose/` | Running Docker Compose multi-container apps |
| `gpu-selection/` | Benchmarking code and finding the optimal GPU |
| `notebook/` | Launching Jupyter notebook servers |
| `vm/` | Provisioning persistent SSH-accessible VMs |
| `storage/` | Uploading, downloading, and managing cloud storage |
| `infer/` | Deploying and querying HuggingFace models for inference |
| `workloads/` | Listing, monitoring, and aborting running jobs |

---

## General Protocol

1. Identify which command(s) the task requires
2. Read the corresponding subfolder(s) before proceeding
3. Upload data dependencies via `storage/` before running scripts
4. Stream output back to Q in real time
5. Download outputs via `storage/` after completion

## Error Handling

When any `lyceum` command fails:

1. Capture full stderr/stdout
2. Report to Q: "Command failed with: [error]. Theory: [why]. Want to try [fix]?"
3. Do not silently retry. Wait for Q confirmation before proceeding.

Common issues:
- **Auth failure**: `LYCEUM_API_KEY` not set or expired. See `auth/`.
- **Machine unavailable**: Check `vm/` for availability alternatives.
- **Timeout**: Increase `--timeout` or ask Q if a larger machine is needed.
- **Storage key not found**: Verify upload succeeded before running. See `storage/`.

## Billing Reminders

Proactively remind Q when resources keep billing after a task ends:

- After launching a VM: "VM is running — terminate it when done." (see `vm/`)
- After deploying an inference model: "Model is live and billing. Spin down when finished." (see `infer/`)
- After launching a notebook: "Notebook server is running. Shut it down when done." (see `notebook/`)