# Artificial Analysis Search Provider Endpoints API: pricing, parameters and code examples

`artificialanalysis/search-provider-endpoints` · data API · Artificial Analysis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/artificial-analysis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=artificialanalysis%2Fsearch-provider-endpoints#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the fastest or cheapest endpoint for a model, or all models a provider hosts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=artificialanalysis%2Fsearch-provider-endpoints#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=artificialanalysis%2Fsearch-provider-endpoints#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "artificialanalysis/search-provider-endpoints"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('artificialanalysis/search-provider-endpoints', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("artificialanalysis/search-provider-endpoints", {});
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
	result, err := c.Run(ctx, "artificialanalysis/search-provider-endpoints", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/artificialanalysis/search-provider-endpoints` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `host` | string |  | API provider slug or name, exact and case-insensitive (e.g. `anthropic`, `amazon_bedrock`, `novita`).  |
| `limit` | number |  | Results per page (1-100).  |
| `query` | string |  | Case-insensitive terms matched against endpoint label, model slug and provider; every term must match.  |
| `cursor` | string |  | Opaque `next_cursor` from the previous page. Pattern: ^[0-9]+$.  |
| `model_param` | string |  | Model slug, exact (e.g. `claude-fable-5-2`). Since 2026-11 this is the release slug, so it matches the endpoints of every reasoning effort (told apart by `label`). Pattern: ^[A-Za-z0-9./:_-]+$.  |
| `include_deprecated` | boolean |  | Include endpoints of deprecated models.  |

## Details

This API searches AI model provider endpoints and returns performance benchmarks, token rates, context windows, and feature compatibility. All request parameters are optional, allowing queries to be filtered by provider slug, model identifier, text search, or pagination cursor.

### Use cases

- Compare median output token speeds and latency across different providers serving the same model.
- List all endpoints and models currently hosted by a specific cloud or inference provider.
- Filter for provider endpoints that support native function calling or JSON mode.
- Locate provider endpoints offering large context window token capacities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/artificialanalysis/search-provider-endpoints" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque `next_cursor` from the previous page. Pattern: ^[0-9]+$. |
| `host` | string | No | API provider slug or name, exact and case-insensitive (e.g. `anthropic`, `amazon_bedrock`, `novita`). |
| `include_deprecated` | boolean | No | Include endpoints of deprecated models. |
| `limit` | number | No | Results per page (1-100). |
| `model_param` | string | No | Model slug, exact (e.g. `claude-fable-5-2`). Since 2026-11 this is the release slug, so it matches the endpoints of every reasoning effort (told apart by `label`). Pattern: ^[A-Za-z0-9./:_-]+$. |
| `query` | string | No | Case-insensitive terms matched against endpoint label, model slug and provider; every term must match. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "next_cursor": "20",
  "observed_at_ms": 1798475616749,
  "query": {
    "cursor": null,
    "host": null,
    "include_deprecated": false,
    "limit": 20,
    "model": null,
    "query": null
  },
  "results": [
    {
      "features": {
        "context_window_tokens": 1000000,
        "function_calling": true,
        "json_mode": false,
        "openai_compatible": true
      },
      "host": {
        "function_calling_url": "https://docs.anthropic.com/en/docs/build-with-claude/tool-use",
        "json_mode_url": "https://docs.anthropic.com/en/docs/build-with-claude/tool-use#json-mode",
        "name": "Anthropic",
        "slug": "anthropic"
      },
      "host_api_id": null,
      "id": "b685b611-fa8f-4d08-b3c3-fd3b6d940e27",
      "intelligence_index_cost_per_task_usd": 11.535681983331164,
      "label": "Claude Opus 5.6 (max)",
      "model": {
        "benchmarks": {
          "automation_bench": 0.9176161779137652,
          "briefcase_elo": 1755.55,
          "critpt_v2_hard": 0.705,
          "frontiercode_2_0": 0.508742171717172,
          "frontierphysics": 0.343767402484084,
          "gdp_pdf_all_pass": 0.42,
          "gdpval": 1768.84,
          "harvey_lab": 0.06666666666666667,
          "hle_diamond": 0.759,
          "mlcr_overall": 0.588888888888889,
          "omniscience": 68.83333333333333,
          "omniscience_accuracy": 0.762,
          "omniscience_non_hallucination": 0.6904761904761905,
          "terminal_bench_4_1": 0.737373737373737,
          "terminal_bench_science": 0.8
        },
        "creator_name": "Anthropic",
        "deprecated": false,
        "intelligence_index": 65.2297308162856,
        "intelligence_index_is_estimated": null,
        "is_open_weights": false,
        "is_reasoning": true,
        "size_class": "large",
        "slug": "claude-opus-5-6",
        "url": "https://artificialanalysis.ai/models/claude-opus-5-6"
      },
      "performance": {
        "end_to_end_response_time_s": null,
        "output_speed_tokens_per_s": {
          "median": 121.062545330769,
          "p05": null,
          "p95": null,
          "q25": null,
          "q75": null
        },
        "reasoning_time_s": null,
        "time_to_first_answer_token_s": 178.863890495464,
        "time_to_first_token_s": {
          "median": 178.863890495464,
          "p05": null,
          "p95": null,
          "q25": null,
          "q75": null
        }
      },
      "price_class": "high",
      "pricing_notes": null,
      "pricing_usd_per_1m_tokens": {
        "cache_hit": 0.2,
        "cache_write": 5,
        "input": 4,
        "output": 20
      },
      "url": "https://artificialanalysis.ai/models/claude-opus-5-6/providers"
    }
  ],
  "source_url": "https://artificialanalysis.ai/leaderboards/providers",
  "table_size": 435,
  "total_matches": 435
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].label` | Endpoint display name, identifying the model version and specific configuration or reasoning effort. |
| `results[].host.slug` | Machine-readable identifier for the infrastructure provider hosting the model. |
| `results[].features.context_window_tokens` | Maximum context length supported by the endpoint, measured in total tokens. |
| `results[].features.function_calling` | Boolean flag indicating whether the endpoint supports structured tool and function execution. |
| `results[].performance.output_speed_tokens_per_s.median` | Median generation rate measured in output tokens per second. |
| `results[].performance.time_to_first_token_s.median` | Median latency from request dispatch to receiving the first token, in seconds. |
| `results[].pricing_usd_per_1m_tokens.input` | Listed input prompt cost in USD per one million tokens. |
| `next_cursor` | Opaque numeric string to pass into the cursor parameter to retrieve the subsequent page of results. |

### Notes

- Results are ordered primarily by the model's Intelligence Index score and secondarily by output speed.
- Pagination is controlled using the limit (up to 100) and cursor parameters, returning null for next_cursor on the final page.
- To view granular latency percentiles across hosts for a single specific model, use [artificialanalysis/list-model-providers](list-model-providers.md).
- Data comes from Artificial Analysis and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/artificialanalysis/search-provider-endpoints.json`](../../../catalog/models/artificialanalysis/search-provider-endpoints.json) · Store page: https://www.sandbase.ai/model/artificialanalysis/search-provider-endpoints
