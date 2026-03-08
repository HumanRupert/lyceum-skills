---
name: infer
description: >
  Deploy HuggingFace models on dedicated GPU instances and run inference against
  them. Use this skill when the user wants to deploy an LLM or vision model for
  repeated querying, run batch inference, process images with a model, or set up
  a persistent model endpoint. Triggers on: "deploy a model", "run inference",
  "serve this model", "query the model", "deploy Llama", "deploy Mistral",
  "run batch inference", "process these images with a model", or any request to
  deploy or query a HuggingFace model on Lyceum. Always remind the user to
  spindown the model when done -- it bills per second until stopped.
license: MIT
compatibility: Requires lyceum CLI. Install with: pip install lyceum-cli
metadata:
  openclaw:
    requires:
      bins:
        - lyceum
---

# Lyceum Infer

Deploy and query HuggingFace models on dedicated A100 GPU instances.

## BILLING WARNING

Deployed models run on A100 GPUs and **bill per second of uptime** until
explicitly spun down. Always remind the user to spindown when finished.

## Typical workflow

```bash
lyceum infer models                                                    # browse available
lyceum infer deploy mistralai/Mistral-Small-24B-Instruct-2501 --hf-token YOUR_TOKEN
lyceum infer chat -m mistralai/Mistral-Small-24B-Instruct-2501 -p "Your prompt here"
lyceum infer spindown mistralai/Mistral-Small-24B-Instruct-2501      # stop billing
```

## Finding model IDs

Go to `https://huggingface.co/<org>/<model>` and copy the `org/model` path.
HF token required for gated models (Llama, most Mistral variants):
https://huggingface.co/settings/tokens

## After querying

Always confirm with the user that they are done before ending the session. If
the user might query again soon, it may be cheaper to leave it running than redeploy.

## Additional resources

- For complete CLI flags and options, see [reference.md](reference.md)
- For usage examples with expected output, see [examples.md](examples.md)
