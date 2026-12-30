# LLM Stats AI Model Leaderboard & Pricing List Leaderboard API: pricing, parameters and code examples

`llm-stats/list-leaderboard` · data API · LLM Stats AI Model Leaderboard & Pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/llm-stats-ai-model-leaderboard-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=llm-stats%2Flist-leaderboard#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Comparing top LLMs by intelligence score, context length, pricing, organization, or open-source availability.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=llm-stats%2Flist-leaderboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=llm-stats%2Flist-leaderboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "llm-stats/list-leaderboard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('llm-stats/list-leaderboard', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("llm-stats/list-leaderboard", {});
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
	result, err := c.Run(ctx, "llm-stats/list-leaderboard", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/llm-stats/list-leaderboard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of models to return (default 25).  |
| `query` | string |  | Optional case-insensitive filter matching model name, model_id, or organization.  |
| `organization` | string |  | Optional case-insensitive organization filter (e.g. Anthropic, OpenAI, DeepSeek, Google).  |
| `open_source_only` | boolean |  | When true, return only open-source models.  |

## Details

This API returns a list of language models evaluated on the llm-stats.com leaderboard, including overall rank scores, benchmark ratings, token pricing, context window lengths, and open-source status. It accepts optional filtering parameters to narrow results by organization, text query, open-source availability, and maximum result count.

### Use cases

- Filter for open-source models to identify candidates for self-hosted infrastructure.
- Compare token input and output pricing against context window sizes across commercial providers.
- Track top-ranked language models across specialized evaluations like GPQA and HLE benchmarks.
- Search for all models released by a specific organization to monitor their release dates and overall scores.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/llm-stats/list-leaderboard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of models to return (default 25). |
| `open_source_only` | boolean | No | When true, return only open-source models. |
| `organization` | string | No | Optional case-insensitive organization filter (e.g. Anthropic, OpenAI, DeepSeek, Google). |
| `query` | string | No | Optional case-insensitive filter matching model name, model_id, or organization. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "context_window": 1000000,
      "gpqa_score": null,
      "hle_score": null,
      "input_price": 4,
      "is_open_source": false,
      "model_id": "claude-opus-5-6",
      "name": "Claude Opus 5.6",
      "organization": "Anthropic",
      "output_price": 20,
      "overall_score": 60.06,
      "release_date": "2026-12-21",
      "swe_bench_verified_score": null,
      "url": "https://llm-stats.com/models/claude-opus-5-6"
    }
  ],
  "returned": 25,
  "total_count": 491,
  "url": "https://llm-stats.com/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].model_id` | Unique slug identifier for the model. |
| `items[].name` | Public display name of the model. |
| `items[].organization` | Entity or company that developed the model. |
| `items[].overall_score` | Composite leaderboard evaluation score. |
| `items[].context_window` | Maximum token context capacity, or null if not reported. |
| `items[].input_price` | API cost per million input tokens, or null if unavailable. |
| `items[].output_price` | API cost per million output tokens, or null if unavailable. |
| `items[].is_open_source` | Boolean flag indicating whether the model is open source. |
| `items[].release_date` | Public release date in ISO YYYY-MM-DD format. |
| `total_count` | Total number of models indexed on the leaderboard matching the query criteria. |

### Notes

- Results default to 25 items per request unless altered using the `limit` parameter.
- The `query` and `organization` parameters perform case-insensitive text matches.
- Benchmark scores like `gpqa_score`, `hle_score`, and `swe_bench_verified_score` return `null` when evaluation data has not been recorded.
- For individual model profiles and extended metrics, see [llm-stats/get-model](get-model.md).
- Data comes from LLM Stats AI Model Leaderboard & Pricing and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/llm-stats/list-leaderboard.json`](../../../catalog/models/llm-stats/list-leaderboard.json) · Store page: https://www.sandbase.ai/model/llm-stats/list-leaderboard
