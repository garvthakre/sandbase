# Ollama model library Models API: pricing, parameters and code examples

`ollama/library-models` · data API · Ollama model library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ollama-model-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ollama%2Flibrary-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate official models (about 240) or filter them by a substring such as `embed`; community models are only reachable through search_models or namespace_models.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Flibrary-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Flibrary-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ollama/library-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ollama/library-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ollama/library-models", {});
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
	result, err := c.Run(ctx, "ollama/library-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ollama/library-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order; the site default is `popular`.  |
| `filter` | string |  | Name filter applied by the site (`embed`).  |

## Details

This endpoint returns all official models in the Ollama library under the `library` namespace, including their capabilities, parameter sizes, download metrics, and tags. Requests take optional parameters to filter model names by substring and sort by popularity or update time. Sending an empty request body returns the entire catalog of official models in a single response.

### Use cases

- Populate a model selection menu with all verified official Ollama models.
- Filter the official library by keywords such as `embed` to locate embedding models.
- Sort the library by popularity to discover the most downloaded models.
- Track recently updated models to check for new releases and parameter sizes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ollama/library-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filter` | string | No | Name filter applied by the site (`embed`). |
| `sort` | string | No | Order; the site default is `popular`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 286,
  "filter": null,
  "models": [
    {
      "capabilities": [
        "tools"
      ],
      "description": "Llama 3.1 is a new state-of-the-art model from Meta available in 8B, 70B and 405B parameter sizes.",
      "model": "llama3.1",
      "name": "llama3.1",
      "namespace": "library",
      "pulls": 122200000,
      "pulls_text": "122.2M",
      "sizes": [
        "8b"
      ],
      "tag_count": 93,
      "updated_at": "2024-11-30T22:34:00Z",
      "updated_relative": "2 years ago",
      "url": "https://ollama.com/library/llama3.1"
    }
  ],
  "observed_at_ms": 1798475614510,
  "sort": "popular",
  "source_url": "https://ollama.com/library?sort=popular"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of models returned in the response matching the query criteria. |
| `models[].name` | Unique model identifier within the official library namespace. |
| `models[].capabilities[]` | Supported model features and capabilities, such as `tools`, `thinking`, or `embedding`. |
| `models[].description` | Short text summary describing the model family, architecture, and parameter variants. |
| `models[].pulls` | Total lifetime download count as an integer. |
| `models[].sizes[]` | List of available parameter size variants, such as `8b` or `70b`. |
| `models[].tag_count` | Total count of published tags and quantization variants for the model. |
| `models[].updated_at` | Date and time the model was last modified, formatted as an ISO 8601 UTC string. |

### Notes

- Results are restricted to official models in the `library` namespace; use [ollama/search-models](search-models.md) or [ollama/namespace-models](namespace-models.md) to query community models.
- The response is unpaginated and returns all matching models at once.
- The `sort` parameter defaults to `popular` when omitted.
- Data comes from Ollama model library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ollama/library-models.json`](../../../catalog/models/ollama/library-models.json) · Store page: https://www.sandbase.ai/model/ollama/library-models
