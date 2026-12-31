# Walmart Autocomplete Suggestions API: pricing, parameters and code examples

`walmart/search-suggest` · data API · Walmart · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/walmart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=walmart%2Fsearch-suggest#inspect)

**Price:** $0.001 per run in this example (actual price may vary) · **Modes:** sync

Get search autocomplete suggestions and their rankings from the Walmart US store based on a partial keyword query.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=walmart%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=walmart%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "walmart/search-suggest", "keyword": "air fr"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('walmart/search-suggest', {'keyword': 'air fr'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("walmart/search-suggest", {
  "keyword": "air fr"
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
	result, err := c.Run(ctx, "walmart/search-suggest", sandbase.Params{
		"keyword": "air fr",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/walmart/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `keyword` | string | yes | The text to complete, up to 120 characters, on the Walmart US store. Longer text is rejected.  |

## Details

This endpoint returns query autocomplete options directly from Walmart US. It requires a text prefix up to 120 characters and supports an optional limit to cap the result count. Results show suggestions in Walmart's native display order without search volume metrics.

### Use cases

- Populate real-time search autocomplete menus in ecommerce applications.
- Discover high-demand search phrases for Walmart product title optimization.
- Track shifts in consumer search recommendations over time.
- Identify common accessory and variation terms tied to a base product.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/walmart/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "air fr"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | The text to complete, up to 120 characters, on the Walmart US store. Longer text is rejected. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 10,
  "platform": "walmart",
  "results": [
    {
      "collected_at": "2026-12-27T14:59:27+00:00",
      "keyword": "air fryer",
      "platform": "walmart",
      "rank": 1
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | The action type executed for this request. |
| `count` | The total number of suggested terms returned. |
| `platform` | The marketplace platform supplying the data. |
| `results[]` | A list of suggestion objects returned in platform order. |
| `results[].collected_at` | The UTC timestamp when the suggestion was retrieved. |
| `results[].keyword` | The completed search term text. |
| `results[].platform` | The platform name for the individual result item. |
| `results[].rank` | The numerical order position of the suggestion on Walmart. |

### Notes

- The keyword input must not exceed 120 characters.
- Pagination is not supported; the endpoint returns approximately 10 ranked suggestions per call.
- The limit parameter restricts the output array size but does not fetch additional items.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/walmart/search-suggest.json`](../../../catalog/models/walmart/search-suggest.json) · Store page: https://www.sandbase.ai/model/walmart/search-suggest
