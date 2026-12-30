# BenchLM Search Models API: pricing, parameters and code examples

`benchlm/search-models` · data API · BenchLM · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/benchlm.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=benchlm%2Fsearch-models#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding the exact BenchLM model slug before calling get_model_benchmarks.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=benchlm%2Fsearch-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=benchlm%2Fsearch-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "benchlm/search-models", "query": "claude"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('benchlm/search-models', {'query': 'claude'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("benchlm/search-models", {
  "query": "claude"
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
	result, err := c.Run(ctx, "benchlm/search-models", sandbase.Params{
		"query": "claude",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/benchlm/search-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of model slugs to return (default 20, max 50).  |
| `query` | string | yes | Keyword to match against BenchLM model slugs (e.g. 'claude', 'gpt', 'gemini', 'llama').  |

## Details

This API searches BenchLM's indexed catalog of AI models and returns matching model slugs and webpage URLs. It requires a text query string to search by keyword, and accepts an optional limit parameter to cap the number of returned results. It is typically used to locate the exact model identifier needed for subsequent benchmark queries.

### Use cases

- Look up exact model slugs before calling the model benchmark endpoint.
- Populate model search and autocomplete dropdowns in an evaluation tool.
- Identify all indexed versions and checkpoints for a specific model family.
- Retrieve direct BenchLM profile URLs for specific model names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/benchlm/search-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "claude"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of model slugs to return (default 20, max 50). |
| `query` | string | Yes | Keyword to match against BenchLM model slugs (e.g. 'claude', 'gpt', 'gemini', 'llama'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "slug": "claude-3-5-haiku",
      "url": "https://benchlm.ai/models/claude-3-5-haiku"
    }
  ],
  "query": "claude",
  "total_matches": 35
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of model records that match the query keyword. |
| `items[].slug` | Unique string identifier for the model used across BenchLM endpoints. |
| `items[].url` | Direct URL to the model's profile page on BenchLM. |
| `query` | Search string submitted in the request. |
| `total_matches` | Total number of models in the catalog that match the query string. |

### Notes

- The `limit` parameter defaults to 20 and has a maximum allowed value of 50.
- Model slugs from `items[].slug` can be passed directly to [benchlm/get-model-benchmarks](get-model-benchmarks.md) to retrieve evaluation metrics.
- If no models match the provided query, `items` returns an empty array and `total_matches` is 0.
- Data comes from BenchLM and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/benchlm/search-models.json`](../../../catalog/models/benchlm/search-models.json) · Store page: https://www.sandbase.ai/model/benchlm/search-models
