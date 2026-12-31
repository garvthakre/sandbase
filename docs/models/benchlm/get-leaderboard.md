# BenchLM Model Leaderboard API: pricing, parameters and code examples

`benchlm/get-leaderboard` · data API · BenchLM · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/benchlm.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=benchlm%2Fget-leaderboard#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Comparing top AI models on the live BenchLM leaderboard by overall score, coding, agentic, reasoning, or API pricing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=benchlm%2Fget-leaderboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=benchlm%2Fget-leaderboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "benchlm/get-leaderboard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('benchlm/get-leaderboard', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("benchlm/get-leaderboard", {});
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
	result, err := c.Run(ctx, "benchlm/get-leaderboard", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/benchlm/get-leaderboard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of ranked models to return (default 20, max 50).  |
| `query` | string |  | Optional substring filter on model name or creator.  |
| `creator` | string |  | Optional creator filter (e.g. 'OpenAI', 'Anthropic', 'Google').  |
| `source_type` | string |  | Optional license/source filter (e.g. 'Proprietary', 'Open Weights').  |

## Details

This API retrieves current ranked LLM performance data from the BenchLM leaderboard, including overall benchmark ratings, domain-specific category scores, and token pricing rates. It accepts an empty payload for default rankings or optional filtering parameters such as creator, source type, text queries, and limit counts.

### Use cases

- Rank top-performing models across specialized capabilities like coding, math, or reasoning.
- Compare input and output API pricing against overall benchmark performance.
- Filter high-ranking open-weights models versus proprietary models.
- Query models produced by a specific creator such as OpenAI, Anthropic, or Google.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/benchlm/get-leaderboard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `creator` | string | No | Optional creator filter (e.g. 'OpenAI', 'Anthropic', 'Google'). |
| `limit` | number | No | Maximum number of ranked models to return (default 20, max 50). |
| `query` | string | No | Optional substring filter on model name or creator. |
| `source_type` | string | No | Optional license/source filter (e.g. 'Proprietary', 'Open Weights'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "last_updated": "2026-12-28",
  "methodology_version": "bench-align-v6.0-2026-11-19",
  "mode": "bench-align-v5",
  "models": [
    {
      "category_scores": {
        "agentic": 95,
        "coding": 96.3,
        "instruction_following": 89.6,
        "knowledge": 88.7,
        "math": 89.8,
        "multilingual": null,
        "multimodal_grounded": 93.6,
        "reasoning": 94.7
      },
      "creator": "OpenAI",
      "evidence_status": "supported",
      "input_price": 8,
      "model": "GPT-6.3 Astra",
      "output_price": 40,
      "overall_score": 95.2,
      "rank": 1,
      "source_type": "Proprietary"
    }
  ],
  "total_models": 50
}
```

### Response fields

| Field | Meaning |
|---|---|
| `last_updated` | The ISO 8601 date (YYYY-MM-DD) when the leaderboard metrics were last refreshed. |
| `total_models` | The total number of evaluated models available in the leaderboard dataset. |
| `models[].rank` | The integer position of the model on the leaderboard based on its overall score. |
| `models[].model` | The display name of the evaluated model. |
| `models[].creator` | The organization or company that developed the model. |
| `models[].overall_score` | The aggregated evaluation score for the model. |
| `models[].category_scores` | A mapping of specific task domain scores, such as coding, reasoning, and math, which may contain null for unmeasured areas. |
| `models[].source_type` | The release classification of the model, such as 'Proprietary' or 'Open Weights'. |
| `models[].input_price` | The API input token pricing rate for the model. |
| `models[].output_price` | The API output token pricing rate for the model. |

### Notes

- The 'limit' parameter accepts a maximum value of 50 models and defaults to 20 when omitted.
- Category scores can return null if a benchmark category has not been tested or is unsupported for that model.
- To retrieve individual model benchmark breakdowns rather than aggregate rankings, query [benchlm/get-model-benchmarks](get-model-benchmarks.md).
- Data comes from BenchLM and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/benchlm/get-leaderboard.json`](../../../catalog/models/benchlm/get-leaderboard.json) · Store page: https://www.sandbase.ai/model/benchlm/get-leaderboard
