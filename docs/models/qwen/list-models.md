# Qwen AI Models & Research Chat Catalog API: pricing, parameters and code examples

`qwen/list-models` · data API · Qwen AI Models & Research · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/qwen-ai-models-research.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=qwen%2Flist-models#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking the currently available Qwen flagship and multimodal models on Qwen Chat.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=qwen%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=qwen%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "qwen/list-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('qwen/list-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("qwen/list-models", {});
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
	result, err := c.Run(ctx, "qwen/list-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/qwen/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter matched against model ID, name, or description.  |

## Details

This API returns the list of active Qwen models published on Qwen Chat, including their IDs, display names, context lengths, and supported feature flags. It accepts an optional text query to filter results across model IDs, names, and descriptions. Leaving the request empty returns all available models.

### Use cases

- Detecting which Qwen models are currently live and available for interaction.
- Checking the maximum context window size supported by each model variant.
- Filtering models that support specific features such as audio or search.
- Populating dynamic model selector dropdowns in an application interface.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/qwen/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter matched against model ID, name, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "model_count": 2,
  "models": [
    {
      "capabilities": [
        "audio"
      ],
      "description": "Qwen3.7-Plus is a high-performance large language model within the Qwen3.7 family, integrating state-of-the-art text and multimodal processing capabilities. ...",
      "id": "qwen3.7-plus",
      "max_context_length": 1000000,
      "name": "Qwen3.7-Plus",
      "owned_by": "qwen"
    }
  ],
  "source_url": "https://chat.qwen.ai/api/models"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `model_count` | The total number of model objects returned in the response array. |
| `models[]` | An array of objects containing details for each available Qwen model. |
| `models[].id` | The unique programmatic identifier string for the model (for example, "qwen3.7-plus"). |
| `models[].name` | The human-readable display name of the model. |
| `models[].description` | A text summary describing the model's capabilities and architecture. |
| `models[].max_context_length` | The maximum supported context window size measured in tokens. |
| `models[].capabilities[]` | List of capability flags supported by the model, such as "audio", "document", or "search". |
| `models[].owned_by` | The organization or namespace that manages the model. |
| `source_url` | The upstream web endpoint URL from which the model metadata was retrieved. |

### Notes

- The optional `query` parameter performs a case-insensitive substring search matching against the model's ID, name, or description.
- The endpoint does not use pagination parameters; all matched models are returned in a single array.
- To track recent software versions and model releases, refer to [qwen/list-latest-releases](list-latest-releases.md).
- Data comes from Qwen AI Models & Research and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/qwen/list-models.json`](../../../catalog/models/qwen/list-models.json) · Store page: https://www.sandbase.ai/model/qwen/list-models
