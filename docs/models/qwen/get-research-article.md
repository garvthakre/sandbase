# Qwen AI Models & Research Get Research Article API: pricing, parameters and code examples

`qwen/get-research-article` · data API · Qwen AI Models & Research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/qwen-ai-models-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=qwen%2Fget-research-article#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full technical details, benchmarks, and usage notes of a Qwen research post returned by list_research.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=qwen%2Fget-research-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=qwen%2Fget-research-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "qwen/get-research-article", "id": "qwen-image-edit-2511"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('qwen/get-research-article', {'id': 'qwen-image-edit-2511'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("qwen/get-research-article", {
  "id": "qwen-image-edit-2511"
});
console.log(result.output ?? result.outputs ?? result);
```

**Go** · [Set up the Go module](../../../sdk/go) and save as `main.go`. Run with `go run .`.

```go
package main

import (
	"context"
	"encoding/json"
	"log"
	"os"
	"time"

	sandbase "github.com/sandbaseai/sandbase/sdk/go"
)

func main() {
	c, err := sandbase.NewClient("")
	if err != nil {
		log.Fatal(err)
	}
	ctx, cancel := context.WithTimeout(context.Background(), 15*time.Minute)
	defer cancel()
	result, err := c.Run(ctx, "qwen/get-research-article", sandbase.Params{
		"id": "qwen-image-edit-2511",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/qwen/get-research-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | Article ID or docs.qwenlm.ai URL from list_research (e.g. qwen-image-edit-2511).  |

## Details

This API retrieves and parses the full text and metadata of a specific Qwen research article from docs.qwenlm.ai. It requires an article identifier or full URL path as input.

### Use cases

- Read benchmark results and model release notes from a specific research post.
- Extract section headings and body text to generate automated summaries of Qwen publications.
- Inspect citation formats and reference information for Qwen models.
- Ingest technical documentation content into a knowledge base or RAG pipeline.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/qwen/get-research-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "qwen-image-edit-2511"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | Article ID or docs.qwenlm.ai URL from list_research (e.g. qwen-image-edit-2511). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content": "Blog\n\nPublication\n\nAbout\n\nTry Qwen Chat\n\nQwen-Image-Edit-2511: Improve Consistency\n\n简体中文\n\nQWEN CHAT GITHUB HUGGING FACE MODELSCOPE DISCORD\n\nWe are excited to...",
  "description": "QWEN CHAT GITHUB HUGGING FACE MODELSCOPE DISCORD We are excited to introduce Qwen-Image-Edit-2511, an enhanced version over Qwen-Image-Edit-2509, featuring m...",
  "headings": [
    "Qwen-Image-Edit-2511: Improve Consistency"
  ],
  "id": "qwen-image-edit-2511",
  "title": "Qwen-Image-Edit-2511: Improve Consistency",
  "url": "https://docs.qwenlm.ai/qwen-image-edit-2511/index.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique slug or identifier of the research article. |
| `title` | The main title of the article. |
| `description` | A brief introductory summary or snippet of the article content. |
| `headings` | An array of text strings representing the section headers found within the article. |
| `headings[]` | A specific section header string from the article body. |
| `content` | The full extracted text content of the article, including navigation labels and body copy separated by newlines. |
| `url` | The full HTTPS URL pointing to the source article on docs.qwenlm.ai. |

### Notes

- The `id` parameter accepts either a short slug like `qwen-image-edit-2511` or a full docs.qwenlm.ai article URL.
- Article identifiers can be discovered using [qwen/list-research](list-research.md).
- The `content` field returns unstructured plain text containing both article body content and site navigation elements.
- Data comes from Qwen AI Models & Research and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/qwen/get-research-article.json`](../../../catalog/models/qwen/get-research-article.json) · Store page: https://www.sandbase.ai/model/qwen/get-research-article
