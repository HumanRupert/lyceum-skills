---
name: storage
description: >
  Upload, download, list, and delete files in Lyceum Cloud storage. Use this skill
  when the user needs to upload data before a run, download results after a run,
  browse what is in their cloud storage, or clean up old files. Storage is the
  bridge between the user's local machine and all Lyceum executions -- scripts
  access it at /lyceum/storage/ at runtime. Triggers on: "upload my data",
  "download the results", "what's in storage", "list my files", "download the
  model", "clean up storage", or any request to move files to/from Lyceum.
  Also run after any execution that saves output files, to show the user what
  is available.
license: MIT
compatibility: Requires lyceum CLI. Install with: pip install lyceum-cli
metadata:
  openclaw:
    requires:
      bins:
        - lyceum
---

# Lyceum Storage

Upload, download, list, and delete files in Lyceum Cloud storage.

## How storage works

Files uploaded to Lyceum storage are available inside any execution at
`/lyceum/storage/<filename>`. Scripts write outputs back to `/lyceum/storage/`
and those files persist after the job finishes.

## Quick reference

```bash
lyceum storage ls                             # list all files
lyceum storage load ./data.csv               # upload a file
lyceum storage load ./dataset/ --recursive   # upload a directory
lyceum storage download results.csv          # download a file
lyceum storage rm old-checkpoint.pt          # delete a file
```

## After any execution

Run `lyceum storage ls` after any job that writes outputs. Show the user the
file listing and ask which files they want to download locally.

## Storage path in scripts

```python
df = pd.read_csv('/lyceum/storage/data/sales.csv')
model.save('/lyceum/storage/models/trained_model.pt')
```

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
