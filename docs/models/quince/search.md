# Quince Product Search API: pricing, parameters and code examples

`quince/search` · data API · Quince · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quince.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quince%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Quince items by keyword (`cashmere sweater`, `gold hoop earrings`, `down jacket`) and pick a `handle` for `product`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quince%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quince%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quince/search", "query": "cashmere sweater"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quince/search', {'query': 'cashmere sweater'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quince/search", {
  "query": "cashmere sweater"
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
	result, err := c.Run(ctx, "quince/search", sandbase.Params{
		"query": "cashmere sweater",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quince/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, starting at 1.  |
| `limit` | number |  | Results per page.  |
| `query` | string | yes | Search keywords, e.g. `cashmere sweater`.  |

## Details

Searches Quince products by keyword and returns matching items broken down by individual colorways. Each result includes the product title, color, price in USD, available sizes, stock status, handle, and product URL. It requires a text query and accepts optional pagination parameters.

### Use cases

- Find product handles by keyword to query detailed product metadata with sibling endpoints.
- Check current colorway-level stock availability and size runs for specific items.
- Monitor selling prices and product categories matching target apparel searches.
- Retrieve product image URLs and direct store links for specific catalog items.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quince/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "cashmere sweater"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Results per page. |
| `page` | number | No | Result page, starting at 1. |
| `query` | string | Yes | Search keywords, e.g. `cashmere sweater`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 2,
  "observed_at_ms": 1798474321403,
  "page": 1,
  "query": "cashmere sweater",
  "results": [
    {
      "category": "Sweaters",
      "color": "Heather Grey",
      "currency": "USD",
      "handle": "women/cashmere/cashmere-crewneck-sweater",
      "image": "https://images.quince.com/6raQtTk7L6V5MruegXEimT/5e495f76b34a5054d2e16416f83c0cf1/W-HKT-3-HGRY-01_EDITED.jpg",
      "in_stock": true,
      "materials": [
        "Cashmere"
      ],
      "max_price": 50,
      "object_id": "2067473662063_Heather Grey",
      "price": 50,
      "product_id": "76",
      "sizes": [
        "XS"
      ],
      "title": "Mongolian Cashmere Crewneck Sweater",
      "url": "https://www.quince.com/women/cashmere/cashmere-crewneck-sweater"
    }
  ],
  "total_pages": 50,
  "total_results": 1187
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_page` | The page number for the next set of search results, or null if on the last page. |
| `total_results` | The total number of matching colorway items across all pages. |
| `results[].handle` | The URL path segment identifying the product, used as an input to detailed product lookups. |
| `results[].color` | The specific colorway name for this search result entry. |
| `results[].price` | The current selling price of the item in USD. |
| `results[].in_stock` | Boolean flag indicating whether this colorway is currently available for purchase. |
| `results[].sizes[]` | List of available garment or product sizes for this colorway. |
| `results[].object_id` | The unique identifier combining the variant ID and color name for the indexed record. |

### Notes

- Quince indexes items by colorway, so multiple entries in `results` can share the same `product_id` and `handle`.
- Pagination is controlled using the `page` and `limit` parameters, starting at page 1.
- Search results omit traditional retail comparison pricing; pass the `handle` to [quince/product](product.md) to retrieve full price comparisons and variant details.
- Data comes from Quince and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quince/search.json`](../../../catalog/models/quince/search.json) · Store page: https://www.sandbase.ai/model/quince/search
