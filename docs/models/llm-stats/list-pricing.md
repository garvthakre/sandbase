# LLM Stats AI Model Leaderboard & Pricing List Pricing API: pricing, parameters and code examples

`llm-stats/list-pricing` · data API · LLM Stats AI Model Leaderboard & Pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/llm-stats-ai-model-leaderboard-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=llm-stats%2Flist-pricing#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Comparing LLM token pricing, score rank, and provider counts across models.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=llm-stats%2Flist-pricing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=llm-stats%2Flist-pricing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "llm-stats/list-pricing"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('llm-stats/list-pricing', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("llm-stats/list-pricing", {});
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
	result, err := c.Run(ctx, "llm-stats/list-pricing", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/llm-stats/list-pricing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of models to return (default 25).  |
| `query` | string |  | Optional case-insensitive filter matching model name, model_id, or organization.  |
| `organization` | string |  | Optional organization filter (e.g. Anthropic, OpenAI, DeepSeek).  |
| `max_input_price` | number |  | Optional maximum input price per 1M tokens in USD.  |

## Details

This API returns a list of large language models along with their API pricing, benchmark scores, ranks, and provider counts. It accepts optional filter parameters such as search queries, target organizations, maximum input price thresholds, and response limits.

### Use cases

- Compare standard and cached token costs per 1M tokens across multiple AI model providers.
- Find top-ranked language models that remain below a specific maximum input price threshold.
- Filter model catalogs by a specific organization to review their available models and pricing.
- Monitor how many API hosting providers currently serve a specific model.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/llm-stats/list-pricing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of models to return (default 25). |
| `max_input_price` | number | No | Optional maximum input price per 1M tokens in USD. |
| `organization` | string | No | Optional organization filter (e.g. Anthropic, OpenAI, DeepSeek). |
| `query` | string | No | Optional case-insensitive filter matching model name, model_id, or organization. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "cached_input_price": 0.2,
      "input_price": 4,
      "model_id": "claude-opus-5-6",
      "name": "Claude Opus 5.6",
      "organization": "Anthropic",
      "output_price": 20,
      "provider_count": 1,
      "score": 60.06,
      "score_rank": 1,
      "url": "https://llm-stats.com/models/claude-opus-5-6"
    }
  ],
  "returned": 25,
  "total_count": 456,
  "url": "https://llm-stats.com/ai-model-pricing-comparison"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | Array of models matching the query and filter criteria. |
| `items[].model_id` | Unique slug identifying the model. |
| `items[].organization` | Name of the organization or company that created the model. |
| `items[].input_price` | Standard input token cost in USD per 1M tokens, or null if unavailable. |
| `items[].cached_input_price` | Cached prompt input token cost in USD per 1M tokens, or null if unavailable. |
| `items[].output_price` | Output completion token cost in USD per 1M tokens, or null if unavailable. |
| `items[].score` | Evaluation benchmark score for the model. |
| `items[].score_rank` | Integer rank of the model ordered by benchmark score. |
| `items[].provider_count` | Number of active API providers hosting this model. |
| `total_count` | Total number of models available in the catalog matching the applied filters. |

### Notes

- Results default to 25 items unless configured using the limit parameter.
- Pricing fields (input_price, cached_input_price, and output_price) are measured in USD per 1M tokens and will be null if no public API pricing is tracked.
- For full details on a specific model, pass its model_id to [llm-stats/get-model](get-model.md), or consult [llm-stats/list-leaderboard](list-leaderboard.md) for pure benchmark standings.
- Data comes from LLM Stats AI Model Leaderboard & Pricing and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/llm-stats/list-pricing.json`](../../../catalog/models/llm-stats/list-pricing.json) · Store page: https://www.sandbase.ai/model/llm-stats/list-pricing
