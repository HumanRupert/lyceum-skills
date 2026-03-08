---
name: workloads
description: >
  List, monitor, and abort running jobs on Lyceum Cloud. Use this skill when the
  user wants to see what is currently running, check execution history, kill a job,
  or find an execution ID from a previous run. Triggers on: "what's running",
  "check my jobs", "list running jobs", "kill that job", "abort the execution",
  "what did I run recently", "show my history", "execution history", or any request
  to manage active or past Lyceum workloads.
license: MIT
compatibility: Requires lyceum CLI. Install with: pip install lyceum-cli
metadata:
  openclaw:
    requires:
      bins:
        - lyceum
---

# Lyceum Workloads

List, monitor, and abort executions on Lyceum Cloud.

## List running jobs

```bash
lyceum workloads list
lyceum workloads list --limit 25
```

Output includes execution ID, type (python/docker/compose), machine, status, and elapsed time.

## Abort a running job

```bash
lyceum workloads abort <execution_id>
```

Use when a training run is stuck, consuming GPU time on a bug, or the user changed their mind.

## View execution history

```bash
lyceum workloads history
lyceum workloads history --limit 50
```

Useful for finding past execution IDs, reviewing what was run, and cost awareness.

## Common flows

**"What's running?"** → `lyceum workloads list`

**"Kill it"** → if you have the execution ID, abort directly; otherwise list first to find it.

**"What did I run recently?"** → `lyceum workloads history --limit 50`

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
