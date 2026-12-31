# Coolblue Netherlands Product Search API: pricing, parameters and code examples

`coolblue-nl/search` · data API · Coolblue Netherlands · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coolblue-netherlands.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coolblue-nl%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Coolblue products and their product_id for product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coolblue-nl%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coolblue-nl%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coolblue-nl/search", "query": "iphone"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coolblue-nl/search', {'query': 'iphone'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coolblue-nl/search", {
  "query": "iphone"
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
	result, err := c.Run(ctx, "coolblue-nl/search", sandbase.Params{
		"query": "iphone",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coolblue-nl/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search keywords, as typed in the Coolblue search box (Dutch or brand/model terms).  |

## Details

This API searches Coolblue.nl using keywords and returns a paginated list of matching products. Each result provides product identifiers, item titles, prices in EUR, review metrics, stock conditions, and links. Requests require a search query string and accept an optional page number.

### Use cases

- Find Coolblue product IDs for specific brand and model keywords to use in item detail lookups.
- Track search result positions and visibility for selected electronics on Coolblue.nl over time.
- Monitor product pricing and stock availability across search categories in the Netherlands.
- Analyze customer satisfaction metrics by comparing review counts and 10-point ratings across search results.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coolblue-nl/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "iphone"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `query` | string | Yes | Search keywords, as typed in the Coolblue search box (Dutch or brand/model terms). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "country": "NL",
  "currency": "EUR",
  "has_more": true,
  "next_page_input": {
    "page": 2,
    "query": "iphone"
  },
  "observed_at_ms": 1798474120870,
  "page": 1,
  "query": "iphone",
  "redirected_to": null,
  "results": [
    {
      "delivery_promise": "Op voorraad",
      "image_url": "https://image.coolblue.nl/500x500/products/1395171669",
      "list_price": null,
      "name": "Apple iPhone 18 Pro 256GB Bordeaux Rood",
      "price": 1409,
      "product_id": 986133,
      "rating": 9.3,
      "review_count": 14,
      "stock_status": "OnStock",
      "url": "https://www.coolblue.nl/product/986133/apple-iphone-18-pro-256gb-bordeaux-rood.html"
    }
  ],
  "total_pages": 20,
  "url": "https://www.coolblue.nl/zoeken?query=iphone"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search keyword string used to produce the search results. |
| `has_more` | A boolean indicating whether there are additional pages of results remaining. |
| `total_pages` | The total number of result pages available for the given search query. |
| `next_page_input.page` | The page number to pass in the next request body to fetch subsequent results. |
| `results[].product_id` | The unique numeric identifier for the product on Coolblue. |
| `results[].name` | The full product title as displayed on Coolblue.nl. |
| `results[].price` | The current selling price of the product in EUR. |
| `results[].list_price` | The original or manufacturer suggested retail price in EUR, or null if no discount is present. |
| `results[].rating` | The average customer rating scored on a 1.0 to 10.0 scale. |
| `results[].stock_status` | The inventory state of the product, such as 'OnStock'. |

### Notes

- The query parameter accepts brand names, model numbers, or Dutch search terms as typed into the Coolblue search bar.
- To retrieve subsequent pages, check that has_more is true and use the parameters provided in next_page_input.
- Pass the returned results[].product_id into [coolblue-nl/product](product.md) to fetch comprehensive specifications and product details.
- Data comes from Coolblue Netherlands and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coolblue-nl/search.json`](../../../catalog/models/coolblue-nl/search.json) · Store page: https://www.sandbase.ai/model/coolblue-nl/search
