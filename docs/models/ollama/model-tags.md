# Ollama model library Model Tags API: pricing, parameters and code examples

`ollama/model-tags` · data API · Ollama model library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ollama-model-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ollama%2Fmodel-tags#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare a model's variants (quantisations, parameter sizes) or pick the tag to pass to tag / layer_metadata.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Fmodel-tags#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Fmodel-tags#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ollama/model-tags", "model_param": "nomic-embed-text"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ollama/model-tags', {'model_param': 'nomic-embed-text'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ollama/model-tags", {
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
	result, err := c.Run(ctx, "ollama/model-tags", sandbase.Params{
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

Same call via the path form: `POST /v1/api/ollama/model-tags` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `model_param` | string | yes | Model name as on ollama.com: `nomic-embed-text` (official, namespace `library`) or `namespace/name` for a community model (e.g. `aiconjured/embeddinggemma-300M-NVFP4-Q8-GGUF`). No `:tag`. Pattern:…  |

## Details

This API retrieves all available tags and associated release metadata for a specific Ollama model. It requires a single model identifier, supporting official library models or community namespace paths without tag suffixes.

### Use cases

- List all available quantization variants and parameter sizes for a model.
- Identify which specific tag or version corresponds to the latest alias.
- Retrieve manifest digests and download sizes to evaluate storage requirements before pulling a model.
- Select a validated tag string to query detailed layer information via [ollama/tag](tag.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ollama/model-tags" \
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
  "count": 3,
  "description": "A high-performing open embedding model with a large token context window.",
  "model": "nomic-embed-text",
  "name": "nomic-embed-text",
  "namespace": "library",
  "observed_at_ms": 1798475614372,
  "pulls": 102000000,
  "pulls_text": "102M",
  "sizes": [],
  "tags": [
    {
      "context_text": "2K",
      "input": "Text",
      "is_latest_alias": false,
      "name": "nomic-embed-text:latest",
      "short_digest": "0a109f422b47",
      "size_text": "274MB",
      "tag": "latest",
      "updated_relative": "2 years ago",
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
| `model` | The base name of the queried model. |
| `capabilities[]` | List of supported model capabilities, such as embedding or text generation. |
| `pulls` | Total number of times the model has been downloaded as an integer. |
| `tags[].tag` | The tag identifier representing the specific model variant or version. |
| `tags[].short_digest` | The 12-character hexadecimal digest representing the manifest for this tag. |
| `tags[].size_text` | The download size of the model variant formatted as a human-readable string with units like MB or GB. |
| `tags[].context_text` | The default context window size supported by the tag variant (e.g., '2K'). |
| `tags[].is_latest_alias` | Boolean indicating whether this tag is the specific version targeted by the 'latest' alias. |

### Notes

- The model_param input must not include a tag or version suffix (e.g., provide 'nomic-embed-text' rather than 'nomic-embed-text:latest').
- Use official model names directly or format community models as 'namespace/name'.
- To inspect specific layer metadata and architecture details for an individual tag found in this response, use the [ollama/tag](tag.md) API.
- Data comes from Ollama model library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ollama/model-tags.json`](../../../catalog/models/ollama/model-tags.json) · Store page: https://www.sandbase.ai/model/ollama/model-tags
