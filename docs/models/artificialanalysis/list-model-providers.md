# Artificial Analysis List Model Providers API: pricing, parameters and code examples

`artificialanalysis/list-model-providers` · data API · Artificial Analysis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/artificial-analysis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=artificialanalysis%2Flist-model-providers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To compare where to run a given model: prices and measured speed per provider.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=artificialanalysis%2Flist-model-providers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=artificialanalysis%2Flist-model-providers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "artificialanalysis/list-model-providers", "slug": "gpt-6-astra"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('artificialanalysis/list-model-providers', {'slug': 'gpt-6-astra'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("artificialanalysis/list-model-providers", {
  "slug": "gpt-6-astra"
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
	result, err := c.Run(ctx, "artificialanalysis/list-model-providers", sandbase.Params{
		"slug": "gpt-6-astra",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/artificialanalysis/list-model-providers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Model slug (e.g. `gpt-6-astra`) or a pasted https://artificialanalysis.ai/models/{slug}/providers URL. Pattern: ^[A-Za-z0-9./:_-]+$.  |

## Details

Returns benchmarked hosting endpoints, token pricing, context window limits, and measured response latency for a single model across multiple inference providers. It requires a target model slug or a full model provider page URL as an input parameter.

### Use cases

- Compare input, output, and prompt-caching token rates across different cloud hosts for a specific model.
- Evaluate median generation speeds in tokens per second to select the fastest inference provider.
- Check provider-specific support for features such as function calling, JSON mode, and context window sizes.
- Inspect median time-to-first-token latencies to optimize response times for real-time streaming applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/artificialanalysis/list-model-providers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "gpt-6-astra"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Model slug (e.g. `gpt-6-astra`) or a pasted https://artificialanalysis.ai/models/{slug}/providers URL. Pattern: ^[A-Za-z0-9./:_-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "endpoints": [
    {
      "features": {
        "context_window_tokens": 1000000,
        "function_calling": true,
        "json_mode": true,
        "openai_compatible": true
      },
      "host": {
        "label": "OpenAI",
        "name": "OpenAI",
        "slug": "openai"
      },
      "host_api_id": null,
      "id": "74624b8d-abbb-471a-a535-b9dcfe4d41e9",
      "intelligence_index_cost_per_task_usd": null,
      "intelligence_index_time_per_task_s": null,
      "label": null,
      "model_slug": "gpt-6-astra",
      "performance": {
        "by_prompt_type": null,
        "end_to_end_response_time_s": null,
        "output_speed_tokens_per_s": {
          "median": 64.5234123604985,
          "p05": null,
          "p95": null,
          "q25": null,
          "q75": null
        },
        "time_to_first_answer_token_s": {
          "input": null,
          "reasoning": null,
          "total": 120.099403391761
        },
        "time_to_first_token_s": {
          "median": 120.099403391761,
          "p05": null,
          "p95": null,
          "q25": null,
          "q75": null
        }
      },
      "price_class": null,
      "pricing_usd_per_1m_tokens": {
        "blended_3_to_1": 20,
        "blended_7_2_1": 7.7,
        "cache_hit": 1,
        "cache_hit_discount_percent": 0.9,
        "cache_hit_rate": 0.99339067738,
        "cache_write": 12.5,
        "input": 10,
        "output": 50
      },
      "slug": "openai_gpt-6-astra",
      "url": "https://artificialanalysis.ai/models/gpt-6-astra/providers"
    }
  ],
  "model_slug": "gpt-6-astra",
  "observed_at_ms": 1798475616977,
  "source_url": "https://artificialanalysis.ai/models/gpt-6-astra/providers"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of benchmarked provider endpoints returned for the model. |
| `endpoints[].host.name` | Display name of the cloud platform or infrastructure provider hosting the model. |
| `endpoints[].features.context_window_tokens` | Maximum context window capacity supported by the provider endpoint, measured in tokens. |
| `endpoints[].features.openai_compatible` | Boolean indicating whether the provider endpoint supports the standard OpenAI API request format. |
| `endpoints[].pricing_usd_per_1m_tokens.input` | Standard input pricing in USD per one million prompt tokens. |
| `endpoints[].pricing_usd_per_1m_tokens.output` | Standard output pricing in USD per one million generated tokens. |
| `endpoints[].pricing_usd_per_1m_tokens.cache_hit` | Discounted input pricing in USD per one million cached prompt tokens. |
| `endpoints[].performance.output_speed_tokens_per_s.median` | Measured median generation throughput expressed in tokens per second. |
| `endpoints[].performance.time_to_first_token_s.median` | Measured median duration in seconds from sending the request until the first token is received. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the benchmark snapshot was observed. |

### Notes

- The `slug` parameter accepts either a standard model identifier obtained via [artificialanalysis/search-models](search-models.md) or a complete Artificial Analysis providers URL.
- Results reflect the default reasoning or performance effort for the release; query [artificialanalysis/search-provider-endpoints](search-provider-endpoints.md) to retrieve endpoints across all effort levels.
- Certain percentile breakdowns (`p05`, `p95`) and task index metrics will return `null` when insufficient benchmark samples exist.
- Data comes from Artificial Analysis and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/artificialanalysis/list-model-providers.json`](../../../catalog/models/artificialanalysis/list-model-providers.json) · Store page: https://www.sandbase.ai/model/artificialanalysis/list-model-providers
