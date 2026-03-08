# lyceum-storage CLI Reference

## lyceum storage ls

List files in cloud storage.

```
lyceum storage ls [prefix] [options]
```

| Flag | Default | Description |
|---|---|---|
| `[prefix]` | — | Optional path prefix to filter (e.g. `models/`, `data/`) |
| `--recursive` | false | List all nested files under the prefix |
| `--max <n>` | 10 | Maximum number of results to return |

---

## lyceum storage load

Upload a file or directory to cloud storage.

```
lyceum storage load <local-path> [options]
```

| Flag | Default | Description |
|---|---|---|
| `<local-path>` | — | Local file or directory path to upload |
| `--key <remote-path>` | filename | Remote storage key (path) for the file or directory prefix |
| `--recursive` | false | Upload a directory and all its contents |
| `--force` | false | Skip confirmation prompt for large directory uploads |

---

## lyceum storage download

Download a file from cloud storage.

```
lyceum storage download <remote-key> [options]
```

| Flag | Default | Description |
|---|---|---|
| `<remote-key>` | — | Storage key of the file to download |
| `--output <local-path>` / `-o` | current dir | Local destination path |

---

## lyceum storage rm

Delete a single file from cloud storage.

```
lyceum storage rm <remote-key> [options]
```

| Flag | Default | Description |
|---|---|---|
| `<remote-key>` | — | Storage key of the file to delete |
| `--force` | false | Skip confirmation prompt |

---

## lyceum storage rmdir

Delete an entire folder (prefix) from cloud storage.

```
lyceum storage rmdir <remote-prefix> [options]
```

| Flag | Default | Description |
|---|---|---|
| `<remote-prefix>` | — | Storage prefix (folder) to delete |
| `--force` | false | Skip confirmation prompt |

---

## Storage path in executions

All Lyceum execution environments (Python, Docker, Compose, VM, Notebook) mount
cloud storage at `/lyceum/storage/`. Use full paths in scripts:

```python
# Read input
with open('/lyceum/storage/config.json') as f:
    config = json.load(f)

# Write output (persists after execution)
df.to_csv('/lyceum/storage/results/output.csv', index=False)
torch.save(model.state_dict(), '/lyceum/storage/models/checkpoint.pt')
```
