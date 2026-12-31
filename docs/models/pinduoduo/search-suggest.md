# Pinduoduo Autocomplete Suggestions API: pricing, parameters and code examples

`pinduoduo/search-suggest` · data API · Pinduoduo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pinduoduo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pinduoduo%2Fsearch-suggest#inspect)

**Price:** $0.0045 per run in this example (actual price may vary) · **Modes:** sync

Get search autocomplete suggestions and trending query tags from Pinduoduo for a given text prefix.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.0045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0045)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pinduoduo%2Fsearch-suggest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pinduoduo%2Fsearch-suggest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pinduoduo/search-suggest", "keyword": "羽绒服"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pinduoduo/search-suggest', {'keyword': '羽绒服'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pinduoduo/search-suggest", {
  "keyword": "羽绒服"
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
	result, err := c.Run(ctx, "pinduoduo/search-suggest", sandbase.Params{
		"keyword": "羽绒服",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pinduoduo/search-suggest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `keyword` | string | yes | What has been typed into the search box, even just the first characters of a product name, up to 60 characters.  |

## Details

This endpoint returns autocomplete keywords suggested by the Pinduoduo search box for partial or full query terms. Results include the platform ranking order and relevant search tags when present. It requires a search keyword string and accepts an optional limit parameter.

### Use cases

- Display autocomplete recommendations inside e-commerce search bars.
- Track popular search variations and related queries for target products.
- Identify trending search terms and search tags associated with specific product categories.
- Expand keyword lists for product listing optimization and catalog discovery.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pinduoduo/search-suggest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "羽绒服"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | What has been typed into the search box, even just the first characters of a product name, up to 60 characters. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_suggest",
  "count": 20,
  "platform": "pinduoduo",
  "results": [
    {
      "collected_at": "2026-12-27T08:42:45+00:00",
      "keyword": "羽绒服男款",
      "platform": "pinduoduo",
      "rank": 1,
      "tags": [
        "近期热搜"
      ]
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `action` | Name of the executed search action. |
| `count` | Total number of search suggestions returned in the response. |
| `platform` | Name of the platform providing the suggestions. |
| `results[].collected_at` | Timestamp indicating when the suggestion data was captured. |
| `results[].keyword` | Suggested search query text. |
| `results[].platform` | Identifier for the platform of the specific result item. |
| `results[].rank` | Display position of the suggested keyword starting from 1. |
| `results[].tags[]` | Platform label attached to the keyword, such as recent hot search markers. |

### Notes

- The keyword parameter accepts strings up to 60 characters.
- Pagination is not supported for this endpoint.
- The limit parameter restricts the maximum number of items returned in the response.
- When no direct matches exist for an obscure query, the response may contain general trending keywords instead.

### Pricing

$0.0045 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pinduoduo/search-suggest.json`](../../../catalog/models/pinduoduo/search-suggest.json) · Store page: https://www.sandbase.ai/model/pinduoduo/search-suggest
