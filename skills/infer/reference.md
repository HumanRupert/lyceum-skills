# lyceum-infer CLI Reference

## lyceum infer models

List available public models and currently deployed models.

```
lyceum infer models
```

Shows both pre-approved public models and your actively deployed private endpoints.

---

## lyceum infer deploy

Deploy a HuggingFace model to a dedicated A100 GPU instance.

```
lyceum infer deploy <model-id> [options]
```

| Argument | Description |
|---|---|
| `<model-id>` | HuggingFace model ID in `org/model` format |

| Flag | Required | Description |
|---|---|---|
| `--hf-token <token>` | For gated models | HuggingFace access token |

**Finding model IDs:** Copy the `org/model` path from `https://huggingface.co/<org>/<model>`.

**Getting HF token:** https://huggingface.co/settings/tokens — required for Llama, Mistral, and other gated models.

---

## lyceum infer chat

Query a deployed model.

```
lyceum infer chat [options]
```

| Flag | Description |
|---|---|
| `-m <model-id>` | Model to query (must be deployed) |
| `-p <prompt-or-file>` | Prompt string or path to a `.txt` file |
| `-b <jsonl-file>` | Batch inference: JSONL file with one `{"prompt": "..."}` per line |
| `-i <image-file>` | Local image file for vision models |
| `--url <image-url>` | Remote image URL for vision models |
| `--dir <directory>` | Directory of images for batch vision inference |
| `--type <format>` | Output format: `json` for structured JSON response |
| `--tokens <n>` | Max output tokens (default: 1000) |
| `--no-stream` | Return full response at once instead of streaming |

### Batch inference JSONL format

```jsonl
{"prompt": "What is machine learning?"}
{"prompt": "Explain gradient descent"}
{"prompt": "What is a transformer?"}
```

---

## lyceum infer spindown

Stop a deployed model and end billing.

```
lyceum infer spindown <model-id>
```

Models keep running and billing until explicitly spun down. The model must be
redeployed before it can be queried again.

---

## Billing note

Deployed models bill per second from deployment until spindown. Redeployment
takes 1–5 minutes. If the user will query again soon, it may be cheaper to
keep the model running.
