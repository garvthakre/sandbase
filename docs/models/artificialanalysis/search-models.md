# Artificial Analysis Model Directory API: pricing, parameters and code examples

`artificialanalysis/search-models` · data API · Artificial Analysis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/artificial-analysis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=artificialanalysis%2Fsearch-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a model's `slug` and `id` for get_model (pass both to read a specific reasoning effort) or list_model_providers, to rank models by intelligence, price or speed, or with `slug` to fetch the rows of…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=artificialanalysis%2Fsearch-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=artificialanalysis%2Fsearch-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "artificialanalysis/search-models"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('artificialanalysis/search-models', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("artificialanalysis/search-models", {});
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
	result, err := c.Run(ctx, "artificialanalysis/search-models", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/artificialanalysis/search-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string |  | Exact model slug, or a pasted https://artificialanalysis.ai/models/{slug} URL. Older leaderboards key one reasoning effort (`claude-fable-5-1` vs `claude-fable-5-1-high`). Since 2026-11 the slug is the release slug…  |
| `limit` | number |  | Results per page (1-100).  |
| `query` | string |  | Case-insensitive terms matched against model name, short name, slug and creator; every whitespace-separated term must match (substring: `deepseek-v3` also matches `deepseek-v3-0324`; use `slug` for an exact row).…  |
| `cursor` | string |  | Opaque `next_cursor` from the previous page. Pattern: ^[0-9]+$.  |
| `creator` | string |  | Creator name filter, case-insensitive substring (e.g. `anthropic`, `openai`).  |
| `reasoning` | boolean |  | Only reasoning (true) or non-reasoning (false) models.  |
| `open_weights` | boolean |  | Only open-weights (true) or proprietary (false) models.  |
| `include_deprecated` | boolean |  | Include models the site marks deprecated. Since 2026-10-17 the leaderboard page serves only current models, so deprecated rows are usually absent and the result is reported as partial coverage. Implied true when `slug`…  |

## Details

This API returns model entries from the Artificial Analysis leaderboard, including Intelligence Index ratings, individual benchmark scores, list token rates, and latency and throughput metrics. All input parameters are optional. Requests can filter models by creator, open-weights status, reasoning support, text search, or exact release slug, and results are paginated using cursors.

### Use cases

- Find model slugs and IDs required to fetch detailed metrics or provider listings.
- Retrieve all reasoning-effort variants and benchmark scores for a specific model release.
- Filter for open-weights or reasoning-capable models from a specific creator.
- Compare models across Intelligence Index scores, token generation speeds, and context window sizes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/artificialanalysis/search-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `creator` | string | No | Creator name filter, case-insensitive substring (e.g. `anthropic`, `openai`). |
| `cursor` | string | No | Opaque `next_cursor` from the previous page. Pattern: ^[0-9]+$. |
| `include_deprecated` | boolean | No | Include models the site marks deprecated. Since 2026-10-17 the leaderboard page serves only current models, so deprecated rows are usually absent and the result is reported as partial coverage. Implied true when `slug` is given. |
| `limit` | number | No | Results per page (1-100). |
| `open_weights` | boolean | No | Only open-weights (true) or proprietary (false) models. |
| `query` | string | No | Case-insensitive terms matched against model name, short name, slug and creator; every whitespace-separated term must match (substring: `deepseek-v3` also matches `deepseek-v3-0324`; use `slug` for an exact row). Punctuation is folded on both sides, so `Claude Sonnet 5.5`, `claude-sonnet-5.5` and `claude-sonnet-5-5` find the same rows. One model per call: a list of several names matches nothing. |
| `reasoning` | boolean | No | Only reasoning (true) or non-reasoning (false) models. |
| `slug` | string | No | Exact model slug, or a pasted https://artificialanalysis.ai/models/{slug} URL. Older leaderboards key one reasoning effort (`claude-fable-5-1` vs `claude-fable-5-1-high`). Since 2026-11 the slug is the release slug (`claude-fable-5-2`), shared by every effort of that release: one slug can return several rows, told apart by `id` and the effort in `name`. Implies `include_deprecated: true`; a deprecated slug matches only while the page lists deprecated rows (use get_model for it otherwise). Combines with the other filters. Pattern: ^[A-Za-z0-9./:_-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "intelligence_index_version": "5.1.1",
  "next_cursor": "20",
  "observed_at_ms": 1798475616731,
  "query": {
    "creator": null,
    "cursor": null,
    "include_deprecated": false,
    "limit": 20,
    "open_weights": null,
    "query": null,
    "reasoning": null,
    "slug": null
  },
  "results": [
    {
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
      "context_window_tokens": 1000000,
      "creator_name": "Anthropic",
      "deprecated": false,
      "id": "a2357475-4e83-47bf-91a7-bf69f9c24c90",
      "intelligence_index": 65.2297308162856,
      "intelligence_index_cost_per_task_usd": 11.535681983331164,
      "intelligence_index_is_estimated": null,
      "is_open_weights": false,
      "is_reasoning": true,
      "name": "Claude Opus 5.6 (Max, Default Fallback)",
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
      "pricing_usd_per_1m_tokens": {
        "cache_hit": 0.2,
        "cache_write": 5,
        "input": 4,
        "output": 20
      },
      "short_name": "Claude Opus 5.6 (max)",
      "size_class": null,
      "slug": "claude-opus-5-6",
      "url": "https://artificialanalysis.ai/models/claude-opus-5-6"
    }
  ],
  "source_url": "https://artificialanalysis.ai/leaderboards/models",
  "table_size": 315,
  "total_matches": 315
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | Unique UUID for the specific model configuration and reasoning effort. |
| `results[].slug` | URL-safe release identifier shared by all reasoning efforts of that model. |
| `results[].intelligence_index` | Composite intelligence score assigned to the model on the leaderboard. |
| `results[].intelligence_index_cost_per_task_usd` | Estimated cost in USD per standard benchmark task, or null if unmeasured. |
| `results[].benchmarks` | Map of benchmark names to evaluated float scores or Elo ratings. |
| `results[].pricing_usd_per_1m_tokens` | List rates in USD per one million tokens for input, output, cache write, and cache hit. |
| `results[].performance.output_speed_tokens_per_s.median` | Median generation throughput measured in tokens per second. |
| `results[].performance.time_to_first_token_s.median` | Median latency in seconds until the first output token is generated. |
| `next_cursor` | Opaque numeric token passed to the cursor parameter to fetch the next page of results. |

### Notes

- Pagination is handled with limit (1 to 100) and the string value from next_cursor.
- A single slug often yields multiple records because different reasoning-effort configurations share the same base release slug.
- Reported token rates reflect general model list pricing; use [artificialanalysis/list-model-providers](list-model-providers.md) or [artificialanalysis/search-provider-endpoints](search-provider-endpoints.md) to inspect specific host provider pricing.
- Pass the returned slug and id into [artificialanalysis/get-model](get-model.md) to view detailed metrics for a single reasoning effort.
- Data comes from Artificial Analysis and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/artificialanalysis/search-models.json`](../../../catalog/models/artificialanalysis/search-models.json) · Store page: https://www.sandbase.ai/model/artificialanalysis/search-models
