# Ollama model library Model API: pricing, parameters and code examples

`ollama/model` · data API · Ollama model library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ollama-model-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ollama%2Fmodel#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a model found by search_models or library_models; use model_tags for every tag and tag for one tag's layers and exact byte sizes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Fmodel#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Fmodel#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ollama/model", "model_param": "nomic-embed-text"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ollama/model', {'model_param': 'nomic-embed-text'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ollama/model", {
  "model_param": "nomic-embed-text"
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
	result, err := c.Run(ctx, "ollama/model", sandbase.Params{
		"model_param": "nomic-embed-text",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ollama/model` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `model_param` | string | yes | Model name as on ollama.com: `nomic-embed-text` (official, namespace `library`) or `namespace/name` for a community model (e.g. `aiconjured/embeddinggemma-300M-NVFP4-Q8-GGUF`). No `:tag`. Pattern:…  |

## Details

This endpoint returns metadata, documentation, and featured tags for an individual Ollama model. It requires a model identifier passed as either a standard library name or a namespace-qualified name without tag suffixes.

### Use cases

- Display model README documentation and external links within a catalog or dashboard.
- Verify supported capabilities such as text generation or embedding support before deployment.
- Inspect featured tags to check context window lengths and file sizes for common model variants.
- Track community adoption by monitoring total pull counts and recent update dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ollama/model" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model_param": "nomic-embed-text"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `model_param` | string | Yes | Model name as on ollama.com: `nomic-embed-text` (official, namespace `library`) or `namespace/name` for a community model (e.g. `aiconjured/embeddinggemma-300M-NVFP4-Q8-GGUF`). No `:tag`. Pattern: ^[A-Za-z0-9._-]+(/[A-Za-z0-9._-]+)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "capabilities": [
    "embedding"
  ],
  "description": "A high-performing open embedding model with a large token context window.",
  "model": "nomic-embed-text",
  "name": "nomic-embed-text",
  "namespace": "library",
  "observed_at_ms": 1798475614708,
  "pulls": 102000000,
  "pulls_text": "102M",
  "readme_links": [
    {
      "label": "Download it here",
      "url": "https://ollama.com/download"
    }
  ],
  "readme_text": "Note: this model requires Ollama 0.1.26 or later. Download it here . It can only be used to generate embeddings. nomic-embed-text is a large context length t...",
  "sizes": [],
  "tags": [
    {
      "context_text": "2K",
      "input": "Text",
      "is_latest_alias": false,
      "name": "nomic-embed-text:latest",
      "size_text": "274MB",
      "tag": "latest",
      "url": "https://ollama.com/library/nomic-embed-text:latest"
    }
  ],
  "tags_url": "https://ollama.com/library/nomic-embed-text/tags",
  "updated_at": "2024-02-21T17:26:00Z",
  "updated_relative": "2 years ago",
  "url": "https://ollama.com/library/nomic-embed-text"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `capabilities[]` | List of functional capabilities supported by the model, such as embedding or text generation. |
| `description` | Short summary text describing the model. |
| `pulls` | Total count of model downloads represented as an integer. |
| `readme_text` | Full text content of the model documentation page. |
| `readme_links[].url` | Destination URL for an external link found within the model documentation. |
| `tags[].tag` | Tag identifier string for a featured version, such as latest or v1.5. |
| `tags[].context_text` | Human-readable context window limit for the tag, such as 2K. |
| `tags[].is_latest_alias` | Boolean indicating whether this tag is the target of the latest alias. |
| `updated_at` | ISO 8601 UTC timestamp showing when the model was last modified. |

### Notes

- The model_param input accepts either an official model name (e.g., nomic-embed-text) or a namespace path (e.g., aiconjured/embeddinggemma-300M-NVFP4-Q8-GGUF) and must not include a :tag suffix.
- The tags list in this response only includes featured tags; use [ollama/model-tags](model-tags.md) to view every available tag.
- To inspect individual layer manifests and exact byte sizes for a specific version, use [ollama/tag](tag.md).
- Data comes from Ollama model library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ollama/model.json`](../../../catalog/models/ollama/model.json) · Store page: https://www.sandbase.ai/model/ollama/model
