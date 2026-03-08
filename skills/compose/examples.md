# lyceum-compose Examples

## Run a basic compose file on CPU

```bash
lyceum compose run docker-compose.yml
```

Streams interleaved service logs with service name prefixes.

---

## ML training pipeline with GPU

**docker-compose.yml:**
```yaml
version: '3.8'
services:
  trainer:
    image: pytorch/pytorch:2.6.0-cuda12.4-cudnn9-runtime
    command: python /lyceum/storage/train.py
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: 1
              capabilities: [gpu]
```

```bash
lyceum compose run docker-compose.yml --machine a100 --timeout 7200
```

---

## Web app + database stack

**docker-compose.yml:**
```yaml
version: '3.8'
services:
  app:
    image: myapp:latest
    depends_on:
      db:
        condition: service_healthy
  db:
    image: postgres:15
    environment:
      - POSTGRES_PASSWORD=secret
    healthcheck:
      test: ["CMD", "pg_isready"]
      interval: 10s
      retries: 5
```

```bash
lyceum compose run docker-compose.yml --machine cpu
```

---

## Worker + queue stack

**docker-compose.yml:**
```yaml
version: '3.8'
services:
  redis:
    image: redis:7-alpine
  worker:
    image: myworker:latest
    environment:
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis
    command: python worker.py
```

```bash
lyceum compose run docker-compose.yml --machine cpu --timeout 3600
```

---

## Run in background and stream logs later

```bash
lyceum compose run docker-compose.yml --machine a100 --detach
# Output: execution_id = exec_abc123

lyceum compose logs exec_abc123
```

---

## With private registry authentication

```bash
lyceum compose run docker-compose.yml \
  --registry-type basic \
  --registry-creds '{"username": "myuser", "password": "mytoken"}' \
  --machine a100
```

---

## Named execution for easier tracking

```bash
lyceum compose run docker-compose.yml \
  --machine a100 \
  --file-name "pipeline-v3-experiment-ablation" \
  --timeout 86400
```

---

## Full workflow: upload → compose run → download

```bash
# 1. Upload script and data
lyceum storage load ./train.py --key train.py
lyceum storage load ./dataset/ --recursive --key data/

# 2. Run the stack
lyceum compose run docker-compose.yml --machine a100 --timeout 7200

# 3. Check and download outputs
lyceum storage ls
lyceum storage download results/model.pt
```
