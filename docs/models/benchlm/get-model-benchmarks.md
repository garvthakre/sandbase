# BenchLM Get Model Benchmarks API: pricing, parameters and code examples

`benchlm/get-model-benchmarks` · data API · BenchLM · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/benchlm.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=benchlm%2Fget-model-benchmarks#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Retrieving benchmark scores (HumanEval, SWE-bench, GPQA, AIME, etc.) and source citations for a single AI model on benchlm.ai.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=benchlm%2Fget-model-benchmarks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=benchlm%2Fget-model-benchmarks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "benchlm/get-model-benchmarks", "slug": "claude-3-5-haiku"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('benchlm/get-model-benchmarks', {'slug': 'claude-3-5-haiku'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("benchlm/get-model-benchmarks", {
  "slug": "claude-3-5-haiku"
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
	result, err := c.Run(ctx, "benchlm/get-model-benchmarks", sandbase.Params{
		"slug": "claude-3-5-haiku",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/benchlm/get-model-benchmarks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full BenchLM model URL (e.g. 'https://benchlm.ai/models/claude-3-5-haiku').  |
| `slug` | string |  | BenchLM model slug (e.g. 'claude-3-5-haiku').  |

## Details

The BenchLM Get Model Benchmarks API returns verified benchmark scores, evaluation categories, and source citations for an individual AI model. It requires identifying the target model using either its BenchLM slug or its full profile URL.

### Use cases

- Displaying detailed benchmark results such as HumanEval or SWE-bench on an AI model profile page.
- Auditing the provenance of reported model performance through source URLs and verification statuses.
- Tracking category-level evaluations across domains like coding, reasoning, and agentic workflows.
- Comparing an individual model's raw numerical scores against baseline metrics in evaluation dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/benchlm/get-model-benchmarks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "claude-3-5-haiku"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | BenchLM model slug (e.g. 'claude-3-5-haiku'). |
| `url` | string | No | Full BenchLM model URL (e.g. 'https://benchlm.ai/models/claude-3-5-haiku'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "benchmarks": [
    {
      "category": "coding",
      "category_label": "Coding",
      "formatted": "88.1%",
      "key": "humaneval",
      "name": "HumanEval",
      "source_label": "Anthropic: Claude 3.5 Haiku and upgraded Claude 3.5 Sonnet model card addendum",
      "source_url": "https://assets.anthropic.com/m/1cd9d098ac3e6467/original/Claude-3-Model-Card-October-Addendum.pdf",
      "value": 88.1,
      "verification_label": "Reported by Anthropic",
      "verification_status": "provider_exact"
    }
  ],
  "categories": [
    {
      "key": "agentic",
      "label": "Agentic",
      "rank": null,
      "score": null,
      "total": 192
    }
  ],
  "creator": "Anthropic",
  "evidence_status": null,
  "last_updated": "2026-12-28",
  "methodology_version": "bench-align-v6.0-2026-11-19",
  "model": "Claude 3.5 Haiku",
  "page_url": "https://benchlm.ai/models/claude-3-5-haiku",
  "public_rank": null,
  "public_rank_total": 227,
  "public_score": null,
  "slug": "claude-3-5-haiku"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `model` | The common display name of the evaluated AI model, such as 'Claude 3.5 Haiku'. |
| `slug` | The unique identifier string for the model used in BenchLM URLs and API queries. |
| `creator` | The organization or provider that developed the model, such as Anthropic. |
| `benchmarks[].name` | The human-readable name of the specific benchmark test, such as 'SWE-bench Verified'. |
| `benchmarks[].value` | The raw numerical benchmark score as a float. |
| `benchmarks[].formatted` | The benchmark score formatted as a display percentage string. |
| `benchmarks[].source_url` | The direct URL to the source paper, model card addendum, or third-party leaderboard report. |
| `benchmarks[].verification_status` | The verification classification code indicating how the score was sourced, such as 'provider_exact' or 'aggregator_verified'. |
| `categories[].key` | The machine-readable identifier for the evaluation domain, such as 'coding' or 'reasoning'. |
| `last_updated` | The ISO 8601 date string (YYYY-MM-DD) indicating when the model's record was last refreshed. |

### Notes

- You can identify the model by providing either `slug` or `url` in the request body.
- If you need to discover valid slugs first, use [benchlm/search-models](search-models.md) or browse rankings via [benchlm/get-leaderboard](get-leaderboard.md).
- Fields such as `public_rank`, `public_score`, and category-level `rank` can be null when aggregate rankings are not calculated for the model.
- Data comes from BenchLM and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/benchlm/get-model-benchmarks.json`](../../../catalog/models/benchlm/get-model-benchmarks.json) · Store page: https://www.sandbase.ai/model/benchlm/get-model-benchmarks
