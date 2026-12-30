# TCGplayer US Listings API: pricing, parameters and code examples

`tcgplayer/listings` · data API · TCGplayer US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tcgplayer-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tcgplayer%2Flistings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After product or search_products, to see who sells a productId and at what price.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Flistings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tcgplayer%2Flistings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tcgplayer/listings", "product_id": 8055}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tcgplayer/listings', {'product_id': 8055})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tcgplayer/listings", {
  "product_id": 8055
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
	result, err := c.Run(ctx, "tcgplayer/listings", sandbase.Params{
		"product_id": 8055,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tcgplayer/listings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; default 1.  |
| `size` | number |  | Listings per page, 1-50; default 10.  |
| `sort` | string |  | Sort field; default price+shipping.  |
| `order` | string |  | Sort order; default asc.  |
| `language` | array |  | Language names, e.g. English, Japanese.  |
| `printing` | array |  | Printing names, e.g. Normal, Holofoil, Reverse Holofoil, Foil.  |
| `condition` | array |  | Condition names as the source spells them, e.g. Near Mint, Lightly Played, Unopened.  |
| `product_id` | number | yes | TCGplayer productId, the number in https://www.tcgplayer.com/product/{productId}.  |

## Details

Returns active marketplace seller listings for a specified TCGplayer product shipping to the United States, sorted by price plus shipping costs. It accepts a required numeric product identifier alongside optional filters for card condition, language, printing type, and pagination controls.

### Use cases

- Find the lowest total price (item plus shipping) currently available for a specific card or product.
- Monitor active inventory levels and available quantities across different card conditions like Near Mint or Lightly Played.
- Inspect seller profiles, verification status, and ratings for a given card listing.
- Aggregate available listing counts grouped by language, printing, condition, and listing type.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tcgplayer/listings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": 8055}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `condition` | array<string> | No | Condition names as the source spells them, e.g. Near Mint, Lightly Played, Unopened. |
| `language` | array<string> | No | Language names, e.g. English, Japanese. |
| `order` | string | No | Sort order; default asc. |
| `page` | number | No | 1-based page; default 1. |
| `printing` | array<string> | No | Printing names, e.g. Normal, Holofoil, Reverse Holofoil, Foil. |
| `product_id` | number | Yes | TCGplayer productId, the number in https://www.tcgplayer.com/product/{productId}. |
| `size` | number | No | Listings per page, 1-50; default 10. |
| `sort` | string | No | Sort field; default price+shipping. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "aggregations": [
    {
      "name": "condition",
      "options": [
        {
          "count": 218,
          "value": "Lightly Played"
        }
      ]
    }
  ],
  "country": "US",
  "currency": "USD",
  "listings": [
    {
      "condition": "Lightly Played",
      "condition_id": 36,
      "custom_description": null,
      "custom_images": [],
      "custom_listing_id": null,
      "custom_title": null,
      "direct_inventory": 0,
      "direct_listing": false,
      "direct_product": true,
      "direct_seller": false,
      "gold_seller": true,
      "language": "English",
      "language_abbreviation": "EN",
      "listed_date": null,
      "listing_id": 917796003,
      "listing_type": "standard",
      "price": 0.11,
      "printing": "Normal",
      "product_id": 8055,
      "quantity": 2,
      "ranked_shipping_price": 1.49,
      "score": 0.10999999940395357,
      "seller_id": "666095",
      "seller_key": "e36b9c8f",
      "seller_location": {
        "city": null,
        "country": null,
        "state": null
      },
      "seller_name": "napkenn",
      "seller_price": 0.11,
      "seller_programs": [
        "Pro"
      ],
      "seller_rating": 100,
      "seller_sales": "7675",
      "seller_shipping_price": 0,
      "shipping_price": 1.49,
      "sku_id": 370774,
      "verified_seller": false
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798477181796,
  "page": 1,
  "product_id": 8055,
  "size": 10,
  "total_results": 495,
  "url": "https://www.tcgplayer.com/product/8055"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `aggregations[].name` | The facet category name for available listing counts, such as condition, language, or listingType. |
| `aggregations[].options[].count` | The total number of available listings matching this facet value. |
| `listings[].listing_id` | Unique integer identifier for the individual marketplace listing. |
| `listings[].price` | Unit price of the item in USD before shipping fees. |
| `listings[].shipping_price` | Calculated shipping cost in USD for this item to a US delivery address. |
| `listings[].quantity` | Number of units available for purchase from this seller. |
| `listings[].condition` | Physical condition name of the listed product, such as Lightly Played or Moderately Played. |
| `listings[].seller_name` | Display name of the merchant selling the product. |
| `listings[].seller_rating` | Feedback rating percentage for the seller, on a scale up to 100. |
| `total_results` | Total count of active listings available for the queried product. |

### Notes

- Obtain product IDs using [tcgplayer/product](product.md) or [tcgplayer/search-products](search-products.md).
- Results are paginated with a 1-based page index, and the page size is capped at a maximum of 50 items per request.
- Condition, printing, and language filter parameters accept arrays of string values that must match exact naming (for example, "Near Mint", "Normal", or "English").
- Data comes from TCGplayer US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tcgplayer/listings.json`](../../../catalog/models/tcgplayer/listings.json) · Store page: https://www.sandbase.ai/model/tcgplayer/listings
