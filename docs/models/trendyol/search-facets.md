# Trendyol Product Search Filters API: pricing, parameters and code examples

`trendyol/search-facets` · data API · Trendyol · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trendyol.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trendyol%2Fsearch-facets#inspect)

**Price:** $0.0045 per run in this example (actual price may vary) · **Modes:** sync

Get available search filters and associated product counts for any search keyword on Trendyol. Filter options include brands, categories, price bands, ratings, and seller types.

## Pricing

- Depends on parameters (`params.limit`).

| parameters | USD |
|---|---|
| limit=1 | 0.0045 |
| limit=200 | 0.0045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.0045 * Math.ceil(Math.min(200.0, Math.max(1.0, (params.limit ?? 200) * 1.0)) / 200.0))`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trendyol%2Fsearch-facets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trendyol%2Fsearch-facets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trendyol/search-facets", "keyword": "iphone"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trendyol/search-facets', {'keyword': 'iphone'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trendyol/search-facets", {
  "keyword": "iphone"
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
	result, err := c.Run(ctx, "trendyol/search-facets", sandbase.Params{
		"keyword": "iphone",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trendyol/search-facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Rows to return, 1 to 200 (default 200). Billed per block of 200 rows. default `200`; range 1–200 |
| `keyword` | string | yes | Search words in Turkish or English, such as kahve makinesi, up to 100 characters. In shop_products it searches inside the store. In categories it searches category names.  |
| `facet_type` | string |  | Keep one kind of filter: all (default), brand, category, price, rating, seller, color or tag.  |

## Details

This endpoint returns search filters and item counts for a given search query on Trendyol. Users must supply a keyword, with optional parameters to restrict the output to specific facet types or adjust the row limit. Returned category and brand identifiers can be used to query specific catalog listings.

### Use cases

- Identify top categories and brands associated with high-volume search terms.
- Retrieve brand and category IDs to construct targeted catalog requests.
- Evaluate product distribution across different seller types and delivery options.
- Analyze available price tiers and rating thresholds for specific product niches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trendyol/search-facets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "iphone"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Search words in Turkish or English, such as kahve makinesi, up to 100 characters. In shop_products it searches inside the store. In categories it searches category names. |
| `facet_type` | string | No | Keep one kind of filter: all (default), brand, category, price, rating, seller, color or tag. |
| `limit` | integer | No | Rows to return, 1 to 200 (default 200). Billed per block of 200 rows. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search_facets",
  "count": 50,
  "platform": "trendyol",
  "results": [
    {
      "collected_at": "2026-12-27T08:46:08+00:00",
      "facet_title": "Uyumlu Marka",
      "facet_type": "other",
      "is_popular": false,
      "platform": "trendyol",
      "product_count": 1951680,
      "rank": 1,
      "raw_type": "DEFAULT",
      "slug": "apple-uyumlu",
      "value_id": "1200132",
      "value_name": "Apple Uyumlu"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of filter rows returned in the response. |
| `results[].facet_title` | The display name of the filter category or group. |
| `results[].facet_type` | The category classification of the filter, such as category, brand, or other. |
| `results[].product_count` | The total number of products matched under this specific filter value. |
| `results[].rank` | The sort order rank of the filter value within its group. |
| `results[].slug` | The URL-friendly identifier string for the filter option. |
| `results[].value_id` | The unique identifier for the filter value, usable in downstream product queries. |
| `results[].value_name` | The display label of the filter value. |

### Notes

- The keyword parameter accepts Turkish or English search text up to 100 characters.
- The endpoint does not support pagination and returns a maximum of 200 filter rows per request.
- Price band filters only show product counts when numerical data is supplied by the platform.
- The value_id field from category and brand results can be used directly as an input parameter in category product searches.

### Pricing

$0.0045 per block of 200 rows: the default 200 rows cost $0.0045, up to 200 rows per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trendyol/search-facets.json`](../../../catalog/models/trendyol/search-facets.json) · Store page: https://www.sandbase.ai/model/trendyol/search-facets
