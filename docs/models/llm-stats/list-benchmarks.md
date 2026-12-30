# LLM Stats AI Model Leaderboard & Pricing List Benchmarks API: pricing, parameters and code examples

`llm-stats/list-benchmarks` · data API · LLM Stats AI Model Leaderboard & Pricing · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/llm-stats-ai-model-leaderboard-pricing.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=llm-stats%2Flist-benchmarks#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

List AI model evaluation benchmarks tracked by LLM Stats with descriptions and URLs. Filter results by category keyword, text query, or limit count.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=llm-stats%2Flist-benchmarks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=llm-stats%2Flist-benchmarks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "llm-stats/list-benchmarks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('llm-stats/list-benchmarks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("llm-stats/list-benchmarks", {});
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
	result, err := c.Run(ctx, "llm-stats/list-benchmarks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/llm-stats/list-benchmarks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of benchmarks to return (default 25).  |
| `query` | string |  | Optional case-insensitive filter matching benchmark name, id, or description.  |
| `category` | string |  | Optional category filter (e.g. coding, reasoning, math, physics).  |

## Details

This API lists AI model evaluation benchmarks tracked by LLM Stats, including identifiers, descriptions, categories, and direct URLs. It accepts optional query parameters to filter results by category keyword, text search, or to limit the number of returned items. When called with an empty request, it returns a default set of available benchmarks.

### Use cases

- Look up benchmark identifiers for filtering model performance on evaluation leaderboards.
- Search for evaluation datasets focused on specific capabilities like coding, math, or reasoning.
- Retrieve benchmark descriptions and category tags to build benchmark catalog interfaces.
- Inspect the total count of AI benchmarks tracked across the platform.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/llm-stats/list-benchmarks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional category filter (e.g. coding, reasoning, math, physics). |
| `limit` | number | No | Maximum number of benchmarks to return (default 25). |
| `query` | string | No | Optional case-insensitive filter matching benchmark name, id, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "benchmark_id": "gpqa",
      "categories": [
        "physics"
      ],
      "description": "A challenging dataset of 448 multiple-choice questions written by domain experts in biology, physics, and chemistry. Questions are Google-proof and extremely...",
      "name": "GPQA",
      "url": "https://llm-stats.com/benchmarks/gpqa"
    }
  ],
  "returned": 25,
  "total_count": 843,
  "url": "https://llm-stats.com/benchmarks"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | Array of benchmark records matching the request criteria. |
| `items[].benchmark_id` | Unique slug identifier for the benchmark, such as 'gpqa' or 'swe-bench-verified'. |
| `items[].name` | Display name of the evaluation benchmark. |
| `items[].description` | Text summary explaining the benchmark's purpose, dataset structure, and domain focus. |
| `items[].categories[]` | List of domain and task categories associated with the benchmark, such as 'reasoning' or 'code'. |
| `items[].url` | Web page URL providing full benchmark details on llm-stats.com. |
| `returned` | The number of benchmark items returned in the current response. |
| `total_count` | Total number of available benchmarks matching the filter criteria across the dataset. |
| `url` | Base URL corresponding to the benchmark listing endpoint. |

### Notes

- The default limit is 25 items if the `limit` parameter is omitted.
- The `query` parameter performs a case-insensitive search across benchmark names, identifiers, and descriptions.
- Benchmark IDs retrieved from this endpoint can be used to query specific evaluation metrics in [llm-stats/list-leaderboard](list-leaderboard.md).
- Data comes from LLM Stats AI Model Leaderboard & Pricing and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/llm-stats/list-benchmarks.json`](../../../catalog/models/llm-stats/list-benchmarks.json) · Store page: https://www.sandbase.ai/model/llm-stats/list-benchmarks
