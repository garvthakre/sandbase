# Fanatics US Product Details API: pricing, parameters and code examples

`fanatics/get-product` · data API · Fanatics US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fanatics-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fanatics%2Fget-product#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use after search_products or list_products with a result's product_id, or when the user pastes a www.fanatics.com product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fanatics%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fanatics%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fanatics/get-product", "product_id": "2420286"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fanatics/get-product', {'product_id': '2420286'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fanatics/get-product", {
  "product_id": "2420286"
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
	result, err := c.Run(ctx, "fanatics/get-product", sandbase.Params{
		"product_id": "2420286",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fanatics/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.fanatics.com product page URL (…/o-…+t-…+p-…+z-…). Mutually exclusive with product_id.  |
| `product_id` | string |  | The Fanatics product id (products[].product_id from a listing, or the _p-<id> part of an image file name). Pattern: ^[0-9]{1,12}$.  |

## Details

Retrieves comprehensive details for a single product listed on Fanatics US using either a product ID or a product page URL. Returned data includes product titles, descriptions, brand, leagues, teams, and high-resolution image URLs. It also provides USD pricing across regular and promotional tiers, review summaries, color variant IDs, and size-by-size availability.

### Use cases

- Verify size-level stock availability and inventory counts after identifying an item via search.
- Extract structured catalog data and breadcrumbs from user-submitted Fanatics URLs.
- Monitor active price changes, sale markdowns, and coupon eligibility for specific apparel.
- Map available color variations and their associated product IDs for catalog ingestion.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fanatics/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "2420286"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `product_id` | string | No | The Fanatics product id (products[].product_id from a listing, or the _p-<id> part of an image file name). Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A www.fanatics.com product page URL (…/o-…+t-…+p-…+z-…). Mutually exclusive with product_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "Fanatics MTO Label",
  "breadcrumb": [
    {
      "key": "o",
      "name": "NBA",
      "url": "https://www.fanatics.com/nba/o-1370+z-938737729-293541727"
    }
  ],
  "categories": [
    {
      "id": 8019,
      "name": "Sweatshirts"
    }
  ],
  "colors": [
    {
      "code": "#000000",
      "name": "Black",
      "product_id": "2420286"
    }
  ],
  "country": "US",
  "coupon_code": "ATTNBA",
  "currency": "USD",
  "description": "Show your team pride all season long with this Pullover Hoodie. This classic layer is crafted from soft, cozy fabric for all-day comfort. The bold graphics a...",
  "details": [
    "Imported"
  ],
  "few_left": false,
  "gender_age_group": [
    "Men"
  ],
  "images": [
    "https://fanatics.frgimages.com/atlanta-hawks/mens-black-atlanta-hawks-primary-logo-pullover-hoodie_pi2420000_ff_2420286_full.jpg?_hv=2"
  ],
  "in_stock": true,
  "is_active": true,
  "is_customized": false,
  "league": [
    "NBA"
  ],
  "observed_at_ms": 1798477535201,
  "on_sale": false,
  "price": {
    "clearance": 64.99,
    "discount": 51.99,
    "label": "COUPON",
    "markdown_percent": 0,
    "regular": 64.99,
    "sale": 64.99
  },
  "product_id": "2420286",
  "product_tags": [],
  "ready_to_ship": true,
  "reviews": {
    "average_rating": 3.8,
    "rating_count": 28,
    "ratings": [
      {
        "count": 5,
        "rating": 1
      }
    ],
    "review_count": 10
  },
  "sizes": [
    {
      "available": true,
      "item_id": "8047933",
      "price": {
        "clearance": 64.99,
        "discount": 51.99,
        "label": "COUPON",
        "markdown_percent": 0,
        "regular": 64.99,
        "sale": 64.99
      },
      "quantity_level": null,
      "quantity_on_hand": null,
      "size": "S"
    }
  ],
  "style_id": 456454,
  "team": [
    "Atlanta Hawks"
  ],
  "title": "Atlanta Hawks Primary Logo Pullover Hoodie - Black",
  "url": "https://www.fanatics.com/nba/atlanta-hawks/atlanta-hawks-primary-logo-pullover-hoodie-black/o-8047+t-70815062+p-5726688654+z-8-3950072959",
  "vendors": [
    "Football Fanatics/Ruppshirts"
  ],
  "web_go_live_date": "2016-04-01"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product_id` | The unique Fanatics identifier for the item as a numeric string. |
| `price.regular` | The standard retail price of the product in USD. |
| `price.discount` | The discounted price in USD after applying promotions or coupons. |
| `sizes[].size` | The garment or product size label, such as "S", "M", or "L". |
| `sizes[].available` | Boolean flag indicating whether this specific size is currently in stock and purchasable. |
| `colors[].product_id` | The distinct product ID associated with an alternate color variant. |
| `images[]` | Direct URL to a product photograph hosted on the Fanatics image CDN. |
| `reviews.average_rating` | The overall customer rating on a scale from 1.0 to 5.0. |

### Notes

- You must pass either product_id or url; providing both or neither will result in an error.
- Stock levels and availability flags represent edge-cached values that may lag live inventory by several minutes.
- To look up product IDs from keywords or team rosters, use [fanatics/search-products](search-products.md) or [fanatics/list-products](list-products.md).
- Data comes from Fanatics US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fanatics/get-product.json`](../../../catalog/models/fanatics/get-product.json) · Store page: https://www.sandbase.ai/model/fanatics/get-product
