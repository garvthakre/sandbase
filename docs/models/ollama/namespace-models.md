# Ollama model library Namespace Models API: pricing, parameters and code examples

`ollama/namespace-models` · data API · Ollama model library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ollama-model-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ollama%2Fnamespace-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List what a publisher has uploaded; the namespace comes from a search card's `namespace`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Fnamespace-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ollama%2Fnamespace-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ollama/namespace-models", "namespace": "aiconjured"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ollama/namespace-models', {'namespace': 'aiconjured'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ollama/namespace-models", {
  "namespace": "aiconjured"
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
	result, err := c.Run(ctx, "ollama/namespace-models", sandbase.Params{
		"namespace": "aiconjured",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ollama/namespace-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Order; the site default is `popular`.  |
| `filter` | string |  | Filter.  |
| `namespace` | string | yes | Publisher handle, e.g. `aiconjured`. Not `library`. Pattern: ^[A-Za-z0-9._-]+$.  |

## Details

This API retrieves public profile details and model listings published under a specific community namespace. It returns publisher metadata such as display names, bios, and links alongside individual model cards. Requests require a publisher namespace handle and accept optional filter and sort parameters.

### Use cases

- Displaying a community publisher's profile, bio, and portfolio in a model catalog.
- Listing all fine-tuned models and quantization variants created by a specific user.
- Sorting a creator's models by download popularity to find their most-used weights.
- Auditing the release dates and feature capabilities of models from an external organization.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ollama/namespace-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"namespace": "aiconjured"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filter` | string | No | Filter. |
| `namespace` | string | Yes | Publisher handle, e.g. `aiconjured`. Not `library`. Pattern: ^[A-Za-z0-9._-]+$. |
| `sort` | string | No | Order; the site default is `popular`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bio": "NVFP4 LLM Models",
  "count": 14,
  "display_name": "aiconjured",
  "filter": null,
  "links": [
    {
      "label": "AIconjured",
      "url": "https://huggingface.co/AIconjured"
    }
  ],
  "models": [
    {
      "capabilities": [
        "vision"
      ],
      "description": "Text + Vision Qwen3.5-9B-Uncensored-HauhauCS-Aggressive-MTP-GGUF-NVFP4",
      "model": "Qwen3.5-9B-Uncensored-HauhauCS-Aggressive-MTP-GGUF-NVFP4",
      "name": "Qwen3.5-9B-Uncensored-HauhauCS-Aggressive-MTP-GGUF-NVFP4",
      "namespace": "aiconjured",
      "pulls": 6427,
      "pulls_text": "6,427",
      "sizes": [],
      "tag_count": 1,
      "updated_at": "2026-09-05T06:39:00Z",
      "updated_relative": "3 months ago",
      "url": "https://ollama.com/aiconjured/Qwen3.5-9B-Uncensored-HauhauCS-Aggressive-MTP-GGUF-NVFP4"
    }
  ],
  "namespace": "aiconjured",
  "observed_at_ms": 1798478178823,
  "sort": "popular",
  "source_url": "https://ollama.com/aiconjured?sort=popular"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `display_name` | Public profile name of the model publisher. |
| `bio` | Short biography or description provided on the publisher's profile. |
| `count` | Total number of models found in the namespace. |
| `links[].url` | External profile or repository URL associated with the publisher. |
| `models[].name` | Full identifier name of the published model. |
| `models[].capabilities[]` | Functional capabilities supported by the model, such as vision. |
| `models[].pulls` | Total count of model pulls or downloads recorded on the platform. |
| `models[].tag_count` | Number of available release tags for the model. |
| `models[].updated_at` | ISO 8601 UTC timestamp of when the model was last modified. |

### Notes

- The namespace parameter must match the pattern ^[A-Za-z0-9._-]+$ and cannot be set to 'library'.
- Namespaces can be discovered from the namespace field in results from [ollama/search-models](search-models.md).
- To view full specifications, parameters, or tags for an individual returned entry, pass the model name to [ollama/model](model.md).
- Data comes from Ollama model library and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ollama/namespace-models.json`](../../../catalog/models/ollama/namespace-models.json) · Store page: https://www.sandbase.ai/model/ollama/namespace-models
