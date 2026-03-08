# lyceum-storage Examples

## List all files

```bash
lyceum storage ls
```

**Output:**
```
data/sales.csv          1.2 MB  2024-03-01
models/experiment-v3.pt 340 MB  2024-03-02
results/report.json     4.5 KB  2024-03-02
```

---

## List a specific folder

```bash
lyceum storage ls models/
```

---

## List recursively

```bash
lyceum storage ls --recursive --max 100
```

---

## Upload a single file

```bash
lyceum storage load ./data.csv
# Uploads to storage root as: data.csv

lyceum storage load ./model.pt --key models/experiment-v3.pt
# Uploads to: models/experiment-v3.pt
```

---

## Upload a directory

```bash
lyceum storage load ./dataset/ --recursive
# Uploads all files under dataset/ to storage root

lyceum storage load ./dataset/ --recursive --key datasets/my-dataset/
# Uploads to: datasets/my-dataset/<filename>

# Skip confirmation for large uploads
lyceum storage load ./dataset/ --recursive --force
```

---

## Download a file

```bash
lyceum storage download results.csv
# Saves to ./results.csv

lyceum storage download models/trained.pt --output ./local-model.pt
# Saves to ./local-model.pt

lyceum storage download configs/prod.json -o ./config.json
```

---

## Delete files

```bash
# Delete a single file (prompts for confirmation)
lyceum storage rm old-checkpoint.pt

# Delete without confirmation
lyceum storage rm old-checkpoint.pt --force

# Delete an entire folder
lyceum storage rmdir old-experiments/

# Delete folder without confirmation
lyceum storage rmdir temp/ --force
```

---

## Full workflow: upload data, run job, download results

```bash
# 1. Upload input data
lyceum storage load ./sales_data.csv --key data/sales_data.csv

# 2. Run the analysis (reads from /lyceum/storage/data/sales_data.csv)
lyceum python run analyze.py

# 3. See what was saved
lyceum storage ls

# 4. Download the output
lyceum storage download report.json --output ./local-report.json
```

---

## Organize storage with folders

```bash
# Upload model artifacts into a versioned folder
lyceum storage load model.pt --key models/v1/model.pt
lyceum storage load config.json --key models/v1/config.json

# Later, list that version
lyceum storage ls models/v1/

# Clean up old version
lyceum storage rmdir models/v1/ --force
```
