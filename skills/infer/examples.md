# lyceum-infer Examples

## Browse available models

```bash
lyceum infer models
```

**Output:**
```
Available public models:
  mistralai/Mistral-Small-24B-Instruct-2501
  meta-llama/Llama-3-8B-Instruct
  ...

Currently deployed:
  (none)
```

---

## Deploy a public model (no token needed)

```bash
lyceum infer deploy mistralai/Mistral-Small-24B-Instruct-2501
```

---

## Deploy a gated model (requires HF token)

```bash
lyceum infer deploy mistralai/Mistral-Small-24B-Instruct-2501 \
  --hf-token hf_xxxxxxxxxxxxxxxx

lyceum infer deploy meta-llama/Llama-3-70B-Instruct \
  --hf-token hf_xxxxxxxxxxxxxxxx
```

---

## Basic prompt

```bash
lyceum infer chat \
  -m mistralai/Mistral-Small-24B-Instruct-2501 \
  -p "Explain backpropagation in simple terms"
```

---

## Prompt from a file

```bash
lyceum infer chat \
  -m mistralai/Mistral-Small-24B-Instruct-2501 \
  -p summary_prompt.txt
```

---

## Request JSON output

```bash
lyceum infer chat \
  -m mistralai/Mistral-Small-24B-Instruct-2501 \
  -p "List 5 common ML optimizer types as JSON with name and description" \
  --type json
```

---

## Control max tokens

```bash
lyceum infer chat \
  -m mistralai/Mistral-Small-24B-Instruct-2501 \
  -p "Summarize this document" \
  --tokens 200
```

---

## Disable streaming (get full response at once)

```bash
lyceum infer chat \
  -m mistralai/Mistral-Small-24B-Instruct-2501 \
  -p "Hello, what can you do?" \
  --no-stream
```

---

## Vision: image from local file

```bash
lyceum infer chat \
  -m gpt-4 \
  -p "Describe the chart shown" \
  -i chart.png
```

---

## Vision: image from URL

```bash
lyceum infer chat \
  -m gpt-4 \
  -p "What is in this image?" \
  --url https://example.com/sample.jpg
```

---

## Vision: directory of images

```bash
lyceum infer chat \
  -m gpt-4 \
  -p "Classify each image as cat or dog" \
  --dir ./images/
```

---

## Batch inference from JSONL

```bash
# requests.jsonl:
# {"prompt": "What is machine learning?"}
# {"prompt": "Explain gradient descent"}

lyceum infer chat -b requests.jsonl
```

---

## Spindown when done

```bash
lyceum infer spindown mistralai/Mistral-Small-24B-Instruct-2501
```

---

## Full workflow: deploy → query → spindown

```bash
# 1. Deploy model
lyceum infer deploy mistralai/Mistral-Small-24B-Instruct-2501 --hf-token $HF_TOKEN

# 2. Query it multiple times
lyceum infer chat -m mistralai/Mistral-Small-24B-Instruct-2501 -p "Prompt 1"
lyceum infer chat -m mistralai/Mistral-Small-24B-Instruct-2501 -p prompt2.txt
lyceum infer chat -b batch_requests.jsonl

# 3. Confirm user is done, then spindown
lyceum infer spindown mistralai/Mistral-Small-24B-Instruct-2501
```
