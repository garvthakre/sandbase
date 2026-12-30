# Vercel List AI Gateway Models API: pricing, parameters and code examples

`vercel/list-ai-gateway-models` · data API · Vercel · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vercel.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vercel%2Flist-ai-gateway-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To compare AI Gateway models and prices, or find which models a provider serves; read one model's page with `get_ai_gateway_model`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Flist-ai-gateway-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Flist-ai-gateway-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vercel/list-ai-gateway-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vercel/list-ai-gateway-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vercel/list-ai-gateway-models", {});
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
	result, err := c.Run(ctx, "vercel/list-ai-gateway-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vercel/list-ai-gateway-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words that must all appear in the id, tags or description, e.g. `claude` or `embedding`.  |
| `type` | string |  | Model type as listed in `types`, e.g. `chat`, `embedding`, `image`.  |
| `limit` | number |  | Results per call, 1 to 500. Defaults to 25.  |
| `offset` | number |  | Skip this many matches; pass the previous `next_offset` (also the continuation).  |
| `provider` | string |  | Creator or serving provider, e.g. `openai`, `anthropic`, `bedrock` (case-insensitive).  |
| `capability` | string |  | Capability tag, e.g. `vision`, `reasoning`, `tool-use`, `open-weights`.  |

## Details

Returns the catalog of models available on Vercel AI Gateway, including context windows, token pricing, capabilities, and serving providers. All request parameters are optional, allowing broad catalog browsing or filtered searches by provider, model type, capability tag, or text query.

### Use cases

- Compare context window sizes and token pricing across available chat and embedding models.
- Identify all models served by a specific cloud or infrastructure provider.
- Filter for models that support explicit features like tool use, reasoning, or vision.
- Retrieve model identifiers to fetch individual model profiles with [vercel/get-ai-gateway-model](get-ai-gateway-model.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vercel/list-ai-gateway-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `capability` | string | No | Capability tag, e.g. `vision`, `reasoning`, `tool-use`, `open-weights`. |
| `limit` | number | No | Results per call, 1 to 500. Defaults to 25. |
| `offset` | number | No | Skip this many matches; pass the previous `next_offset` (also the continuation). |
| `provider` | string | No | Creator or serving provider, e.g. `openai`, `anthropic`, `bedrock` (case-insensitive). |
| `q` | string | No | Words that must all appear in the id, tags or description, e.g. `claude` or `embedding`. |
| `type` | string | No | Model type as listed in `types`, e.g. `chat`, `embedding`, `image`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "listed_count": 538,
  "models": [
    {
      "cached_input_price_per_million": 0.0015,
      "capabilities": [
        "reasoning"
      ],
      "context_text": "1.0M",
      "context_window": 1000000,
      "creator": "deepseek",
      "description": "12/14 snapshot of DeepSeek V4.1 Flash, with stronger long-horizon agent performance, parallel tool calls that shorten end-to-end task time, and improved comp...",
      "id": "deepseek/deepseek-v4.1-flash-1214",
      "input_price_per_million": 0.05,
      "max_output_tokens": 1000000,
      "output_price_per_million": 0.22,
      "providers": [
        "deepseek"
      ],
      "rank": 1,
      "type": "chat",
      "url": "<https://vercel.com/ai-gateway/models/deepseek/deepseek-v4.1-flash-1214>",
      "zero_data_retention": true
    }
  ],
  "next_offset": 25,
  "observed_at_ms": 1798475371801,
  "query": {
    "capability": null,
    "limit": 25,
    "offset": 0,
    "provider": null,
    "q": null,
    "type": null
  },
  "source_url": "https://vercel.com/ai-gateway/models.md",
  "total_count": 538,
  "types": [
    "chat"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `models[].id` | The unique identifier of the model, typically formatted as creator/model-name. |
| `models[].creator` | The organization or entity that created the underlying model. |
| `models[].type` | The functional category of the model, such as chat, decision, or embedding. |
| `models[].context_window` | The maximum number of tokens supported in the model's context window. |
| `models[].input_price_per_million` | The cost in USD per one million standard input tokens, or null if unpriced or free. |
| `models[].output_price_per_million` | The cost in USD per one million generated output tokens, or null if unpriced or free. |
| `models[].capabilities` | List of capability tags supported by the model, such as reasoning, tool-use, or structured-output. |
| `models[].providers` | List of infrastructure providers that serve this model through the gateway. |
| `models[].zero_data_retention` | Boolean flag indicating whether the model guarantees zero data retention for requests. |
| `next_offset` | The offset value to pass into the subsequent request to retrieve the next page of results. |

### Notes

- Pagination is controlled using `limit` (between 1 and 500, default 25) and `offset`, where `next_offset` from the response indicates the next offset value.
- The `provider` parameter is case-insensitive and matches both the original model creator and any downstream serving provider.
- Detailed single-model information can be looked up using [vercel/get-ai-gateway-model](get-ai-gateway-model.md).
- Data comes from Vercel and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vercel/list-ai-gateway-models.json`](../../../catalog/models/vercel/list-ai-gateway-models.json) · Store page: https://www.sandbase.ai/model/vercel/list-ai-gateway-models
