# lyceum-docker Examples

## Run a public image with a command

```bash
lyceum docker run python:3.11 --command "python -c 'import sys; print(sys.version)'"
```

**Output:**
```
3.11.7 (main, Dec  8 2023, 18:56:58) [GCC 11.4.0]
```

---

## Train on GPU with PyTorch image

```bash
lyceum docker run pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime \
  --machine a100 \
  --command "python /lyceum/storage/train.py" \
  --timeout 3600
```

---

## Inject environment variables

```bash
lyceum docker run myimage:latest \
  --env API_KEY=sk-abc123 \
  --env MODEL_PATH=/lyceum/storage/model.pt \
  --env DEBUG=true \
  --command "python app.py"
```

---

## Run a long job in the background

```bash
# Start detached
lyceum docker run pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime \
  --machine a100 \
  --command "python /lyceum/storage/train.py" \
  --timeout 7200 \
  --detach
# Output: execution_id = exec_xyz789

# Stream logs later
lyceum docker logs exec_xyz789
```

---

## Private Docker Hub image

```bash
lyceum docker run myorg/private-image:latest \
  --registry-type basic \
  --registry-creds '{"username": "myuser", "password": "mypassword"}' \
  --command "python run.py"
```

---

## Private AWS ECR image

```bash
lyceum docker run 123456789.dkr.ecr.us-east-1.amazonaws.com/myimage:latest \
  --registry-type aws \
  --registry-creds '{"access_key_id": "AKIA...", "secret_access_key": "...", "region": "us-east-1"}' \
  --machine a100 \
  --command "python train.py"
```

---

## Name the execution for tracking

```bash
lyceum docker run myimage:v2 \
  --file-name "experiment-2024-ablation" \
  --machine a100 \
  --command "python train.py"
```

---

## Full workflow: upload → docker run → download

```bash
# 1. Upload training script and data
lyceum storage load ./train.py --key train.py
lyceum storage load ./data.csv --key data/data.csv

# 2. Run container
lyceum docker run pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime \
  --machine a100 \
  --command "python /lyceum/storage/train.py" \
  --timeout 3600

# 3. Check and download results
lyceum storage ls
lyceum storage download results/model.pt
```
