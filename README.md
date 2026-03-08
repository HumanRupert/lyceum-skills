# lyceum-skills

Agent Skills for [Lyceum Cloud](https://lyceum.technology) — run Python scripts, Docker containers,
Jupyter notebooks, and ML inference on GPU infrastructure directly from your AI agent.

## Available Skills

| Command | Description |
|---|---|
| `/lyceum:auth` | Authenticate with Lyceum Cloud |
| `/lyceum:python` | Run Python scripts on CPU or GPU |
| `/lyceum:docker` | Run Docker containers on Lyceum Cloud |
| `/lyceum:compose` | Run Docker Compose multi-container apps |
| `/lyceum:workloads` | List, monitor, and abort running jobs |
| `/lyceum:notebook` | Launch Jupyter notebook servers |
| `/lyceum:vm` | Provision persistent SSH-accessible VMs |
| `/lyceum:gpu-selection` | Benchmark your code and find the optimal GPU |
| `/lyceum:storage` | Upload, download, and manage cloud storage |
| `/lyceum:infer` | Deploy and query HuggingFace models for inference |

---

## Prerequisites

```bash
pip install lyceum-cli
```

Set your API key (get it at [dashboard.lyceum.technology](https://dashboard.lyceum.technology)):

```bash
echo 'export LYCEUM_API_KEY=lk_xxxxxxxxxxxxxxxx' >> ~/.zshrc
source ~/.zshrc
```

---

## Installation

### Claude Code (recommended)

```bash
# 1. Register the marketplace
/plugin marketplace add HumanRupert/lyceum-skills

# 2. Install the plugin
/plugin install lyceum@semantic

# 3. Authenticate (first time only)
/lyceum:auth
```

**Test locally** (during development):
```bash
claude --plugin-dir .
```

### Claude Code — Manual

```bash
git clone https://github.com/HumanRupert/lyceum-skills
cp -r lyceum-skills/skills/* ~/.claude/skills/
```

### OpenClaw

**Option A — Copy**

```bash
cp -r skills/* ~/.openclaw/skills/
```

**Option B — Symlink (keeps skills up to date with git pull)**

```bash
git clone https://github.com/HumanRupert/lyceum-skills
ln -s $(pwd)/lyceum-skills/skills/* ~/.openclaw/skills/
```

Then add your Lyceum API key to `~/.openclaw/openclaw.json`:

```json
{
  "skills": {
    "entries": {
      "auth": { "enabled": true, "env": { "LYCEUM_API_KEY": "your-key-here" } },
      "python": { "enabled": true },
      "docker": { "enabled": true },
      "compose": { "enabled": true },
      "workloads": { "enabled": true },
      "notebook": { "enabled": true },
      "vm": { "enabled": true },
      "gpu-selection": { "enabled": true },
      "storage": { "enabled": true },
      "infer": { "enabled": true }
    }
  }
}
```

---

## Usage Examples

### Train a PyTorch model on GPU

```
You: here's my training script [pastes code]. run it on an A100.

Agent: runs lyceum python run train.py --machine gpu.a100
       streams output back, then shows what was saved to storage
```

### Let Lyceum pick the right GPU

```
You: I don't know which GPU I need for this. figure it out.

Agent: runs lyceum gpu-selection run train.py --optimize cost
       returns memory breakdown, compatible GPUs, cost estimates, and
       a recommended run command
```

### Upload data, run analysis, download results

```
You: upload sales_data.csv and run analyze.py on it

Agent: lyceum storage load ./sales_data.csv --key data/sales_data.csv
       lyceum python run analyze.py
       lyceum storage ls
       lyceum storage download report.json
```

### Run a Docker container with a specific CUDA version

```
You: run train.py using the PyTorch 2.6 CUDA 12.4 image on A100

Agent: lyceum docker run pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime \
         --machine a100 \
         --command "python /lyceum/storage/train.py" \
         --timeout 3600
```

### Interactive data exploration in Jupyter

```
You: launch a Jupyter notebook on GPU so I can explore the dataset

Agent: lyceum notebook launch --machine a100
       returns the notebook URL to open in your browser
```

### Deploy an LLM and run inference

```
You: deploy Mistral 24B and ask it to summarize this document

Agent: lyceum infer deploy mistralai/Mistral-Small-24B-Instruct-2501 --hf-token ...
       lyceum infer chat -m mistralai/Mistral-Small-24B-Instruct-2501 -p summary_prompt.txt
       [when done]
       lyceum infer spindown mistralai/Mistral-Small-24B-Instruct-2501
```

### Start a persistent VM for long-running work

```
You: spin up an A100 VM, I'll SSH in and work there for a few hours

Agent: lyceum vm availability
       lyceum vm start --hardware-profile a100 --key "$(cat ~/.ssh/id_rsa.pub)"
       returns SSH connection details
       [reminds you to terminate when done to stop billing]
```

### Monitor and manage running jobs

```
You: what's currently running? kill the slow one.

Agent: lyceum workloads list
       [shows running executions]
       lyceum workloads abort <execution_id>
```

---

## License

MIT
