# lyceum-notebook Examples

## Launch a CPU notebook (default)

```bash
lyceum notebook launch
```

**Output:**
```
Notebook server starting...
URL: http://jupyter.lyceum.technology/session/abc123?token=lyceum
Time remaining: 300 seconds
```

Open the URL in your browser to start using the notebook.

---

## Launch a GPU notebook on A100

```bash
lyceum notebook launch --machine a100
```

---

## Launch with scipy image (pandas, matplotlib included)

```bash
lyceum notebook launch --image jupyter/scipy-notebook:latest
```

---

## Launch with max timeout (10 minutes)

```bash
lyceum notebook launch --machine a100 --timeout 600
```

---

## Launch with a custom token

```bash
lyceum notebook launch --token mysecrettoken123
# Access URL: http://...?token=mysecrettoken123
```

---

## List running notebooks

```bash
lyceum notebook list
```

**Output:**
```
ID             MACHINE    STATUS    URL                                    TIME LEFT
exec_abc123    a100       running   http://jupyter.../session/abc123       8m 30s
```

---

## Stop a notebook

```bash
lyceum notebook stop exec_abc123
```

---

## Interactive GPU exploration session

```bash
# 1. Upload data first
lyceum storage load ./dataset.csv --key dataset.csv

# 2. Launch GPU notebook
lyceum notebook launch --machine a100 --timeout 600

# 3. In the notebook, access data at:
#    /lyceum/storage/dataset.csv

# 4. Save results to storage from the notebook:
#    df.to_csv('/lyceum/storage/analysis_results.csv')

# 5. After session ends, download
lyceum storage download analysis_results.csv
```

---

## Suggest VM for longer sessions

If the user needs more than 10 minutes, suggest:
> The notebook session is limited to 10 minutes. For longer interactive sessions,
> I can provision a persistent VM with SSH access and no timeout using the
> lyceum-vm skill. Would you like that instead?
