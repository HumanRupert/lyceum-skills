# lyceum-python Examples

## Run a simple Python file on CPU

```bash
lyceum python run analyze.py
```

Streams stdout/stderr in real-time. Output is shown verbatim.

---

## Run inline code

```bash
lyceum python run "import sys; print(sys.version)"
```

**Output:**
```
3.11.7 (main, Dec  8 2023, 18:56:58) [GCC 11.4.0]
```

---

## Train an ML model on A100

```bash
lyceum python run train.py --machine gpu.a100 --requirements requirements.txt
```

---

## Pass inline requirements (no file needed)

```bash
lyceum python run train.py \
  --machine gpu.a100 \
  --requirements "torch torchvision numpy pandas"
```

---

## Pass arguments to the script

```bash
lyceum python run train.py --machine gpu.a100 -- --epochs 50 --batch-size 64 --lr 0.001
```

Script receives `sys.argv = ['train.py', '--epochs', '50', '--batch-size', '64', '--lr', '0.001']`.

---

## Run in background and poll later

```bash
# Start detached
lyceum python run train.py --machine gpu.a100 --detach --timeout 7200
# Output: execution_id = exec_abc123

# Stream logs when ready
lyceum python logs exec_abc123
```

---

## Script pasted in conversation

When the user pastes code directly into chat, save it first:

```bash
cat > /tmp/lyceum_run.py << 'PYEOF'
import torch
print(torch.cuda.is_available())
PYEOF

lyceum python run /tmp/lyceum_run.py --machine gpu.a100
```

---

## Set up workspace config for a project

```bash
# Do once per project
lyceum python config init \
  --requirements requirements.txt \
  --machine gpu.a100

# Show saved config
lyceum python config show

# All future runs use saved defaults
lyceum python run train.py
lyceum python run eval.py
```

---

## Full vibecoding workflow

```bash
# 1. Upload data
lyceum storage load ./dataset/ --recursive --key data/

# 2. Run training
lyceum python run train.py --machine gpu.a100 --requirements requirements.txt

# 3. Check what was saved
lyceum storage ls

# 4. Download results
lyceum storage download results/metrics.json
lyceum storage download models/best_model.pt
```
