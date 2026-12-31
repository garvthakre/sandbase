# Tradera Item Search API: pricing, parameters and code examples

`tradera/search` · data API · Tradera · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tradera.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tradera%2Fsearch#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding items on Tradera, or comparing what similar items sold for: set status to sold, which reaches back about four months.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tradera%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tradera%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tradera/search", "query": "thinkpad"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tradera/search', {'query': 'thinkpad'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tradera/search", {
  "query": "thinkpad"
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
	result, err := c.Run(ctx, "tradera/search", sandbase.Params{
		"query": "thinkpad",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tradera/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Default 1.  |
| `sort` | string |  | Leave out for Tradera's own order: relevance, or newest in some categories. Price orders use price_sek.  |
| `query` | string |  | Words that must all match, best in Swedish, e.g. ratt logitech. Give query, category_id or both.  |
| `status` | string |  | Default active. unsold is closed without a sale.  |
| `max_price` | number |  | SEK, inclusive. Compared with price_sek, as min_price.  |
| `min_price` | number |  | SEK, inclusive. Compared with price_sek, also for sold listings, so sold_price_sek can fall outside.  |
| `category_id` | number |  | A Tradera category number, e.g. 302393 for laptops, from categories.  |
| `seller_type` | string |  | Leave out for both.  |
| `buyer_region` | string |  | Where the buyer is. eu keeps sellers who sell to the EU or everywhere, international those who sell everywhere. Default sweden keeps all.  |
| `listing_type` | string |  | auction and fixed_price both include auctions with a buy-now price. contact_only is adverts, mostly vehicles. Leave out for all.  |

## Details

The Tradera Search API returns listings from Tradera matching text queries, categories, or both. Results include active, sold, or unsold items with current pricing, bid counts, seller details, item attributes, and domestic shipping options. Requests require either a text query or a numeric category ID.

### Use cases

- Search for currently active auctions and fixed-price listings for specific electronics or collectibles.
- Retrieve historical sales data up to four months back to evaluate market prices for used items.
- Monitor specific categories for newly listed items filtered by maximum price and seller location.
- Screen for private sellers offering local pickup or specific domestic shipping carriers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tradera/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "thinkpad"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buyer_region` | string | No | Where the buyer is. eu keeps sellers who sell to the EU or everywhere, international those who sell everywhere. Default sweden keeps all. |
| `category_id` | number | No | A Tradera category number, e.g. 302393 for laptops, from categories. |
| `listing_type` | string | No | auction and fixed_price both include auctions with a buy-now price. contact_only is adverts, mostly vehicles. Leave out for all. |
| `max_price` | number | No | SEK, inclusive. Compared with price_sek, as min_price. |
| `min_price` | number | No | SEK, inclusive. Compared with price_sek, also for sold listings, so sold_price_sek can fall outside. |
| `page` | number | No | Default 1. |
| `query` | string | No | Words that must all match, best in Swedish, e.g. ratt logitech. Give query, category_id or both. |
| `seller_type` | string | No | Leave out for both. |
| `sort` | string | No | Leave out for Tradera's own order: relevance, or newest in some categories. Price orders use price_sek. |
| `status` | string | No | Default active. unsold is closed without a sale. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 80,
  "currency": "SEK",
  "next_page": 2,
  "observed_at_ms": 1798476489070,
  "page": 1,
  "page_count": 13,
  "results": [
    {
      "accepts_offers": true,
      "active": true,
      "attributes": [
        {
          "name": "computer_brand",
          "values": [
            "Lenovo"
          ]
        }
      ],
      "bid_count": 0,
      "buy_now_price_sek": 1802,
      "category_id": 302393,
      "condition": "Mycket gott skick",
      "domestic_shipping": {
        "options": [
          {
            "carrier": "BringDenmark",
            "price_sek": 100
          }
        ],
        "pickup_available": false,
        "pickup_only": false
      },
      "ends_at": "2027-01-24T23:18:00Z",
      "listing_id": 763348490,
      "listing_type": "fixed_price",
      "original_price_sek": null,
      "photo": "https://img.tradera.net/images/406/670080406_2871a45c-dfd2-4fc6-8856-cf55760b6460.jpg",
      "price_sek": 1802,
      "seller": {
        "country": "DK",
        "name": "Tryghed",
        "seller_id": 6099240,
        "type": "private"
      },
      "sold_price_sek": null,
      "starts_at": "2026-11-25T23:18:00Z",
      "title": "Lenovo ThinkPad T460",
      "url": "https://www.tradera.com/item/302393/763348490/lenovo-thinkpad-t460"
    }
  ],
  "sort": "relevance",
  "total_count": 997
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].listing_id` | The unique numeric identifier for the Tradera listing. |
| `results[].listing_type` | The listing format, such as auction, fixed_price, or contact_only. |
| `results[].price_sek` | The current bid or fixed purchase price in Swedish Krona (SEK). |
| `results[].sold_price_sek` | The final realized sale price in SEK, or null if the item is still active or closed without a sale. |
| `results[].ends_at` | The ISO 8601 UTC timestamp indicating when the listing closes. |
| `results[].seller.country` | Two-letter ISO country code representing where the seller is located. |
| `results[].domestic_shipping.options[].price_sek` | Shipping cost in SEK for delivery within the seller's country by the specified carrier. |
| `results[].attributes[].values` | An array of structured specification values defined for the listing's category, such as brand or RAM size. |
| `page_count` | Total number of result pages available for the given search criteria, up to a maximum of 125. |

### Notes

- Requests must include at least `query`, `category_id`, or both; valid category IDs can be looked up via [tradera/categories](categories.md).
- Pagination returns up to 80 items per page and caps at page 125.
- Set `status` to `sold` to retrieve historical completed listings, which reach back approximately four months.
- Full item descriptions, international shipping costs, and buyer protection fees are available via [tradera/listing](listing.md).
- Data comes from Tradera and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tradera/search.json`](../../../catalog/models/tradera/search.json) · Store page: https://www.sandbase.ai/model/tradera/search
