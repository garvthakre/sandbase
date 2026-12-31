# Flipp Item Deals API: pricing, parameters and code examples

`flipp/search-deals` · data API · Flipp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/flipp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=flipp%2Fsearch-deals#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Comparing who has an item on sale this week near a location, or finding coupons for a brand.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=flipp%2Fsearch-deals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=flipp%2Fsearch-deals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "flipp/search-deals", "postal_code": "10001", "query": "milk"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('flipp/search-deals', {'postal_code': '10001', 'query': 'milk'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("flipp/search-deals", {
  "postal_code": "10001",
  "query": "milk"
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
	result, err := c.Run(ctx, "flipp/search-deals", sandbase.Params{
		"postal_code": "10001",
		"query": "milk",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/flipp/search-deals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items per list (weekly-ad items, online items, coupons).  |
| `query` | string | yes | Product, brand or keyword.  |
| `merchant` | string |  | Retailer name to keep, matched case- and punctuation-insensitively as a substring (cvs matches CVS Pharmacy).  |
| `postal_code` | string | yes | US ZIP code (10001, ZIP+4 accepted) or Canadian postal code (M5V 2T6); the format picks the US or Canadian Flipp catalogue.  |

## Details

This API searches weekly circulars, online promotions, and digital coupons near a US ZIP code or Canadian postal code for a product, brand, or keyword. It returns matching flyer items with sale prices and valid date ranges, online listings with ratings, digital coupons, and retailer aggregate counts. Requests require a postal code and search query, with optional parameters to limit result counts or filter by a specific merchant.

### Use cases

- Compare weekly circular prices for grocery staples across local supermarkets.
- Find digital manufacturer coupons and redemption terms for a target brand.
- Filter discounted products to a specific retailer to build an in-store shopping list.
- Retrieve flyer identifiers for on-sale items to inspect full circulars via [flipp/get-flyer](get-flyer.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/flipp/search-deals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"postal_code": "10001", "query": "milk"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum items per list (weekly-ad items, online items, coupons). |
| `merchant` | string | No | Retailer name to keep, matched case- and punctuation-insensitively as a substring (cvs matches CVS Pharmacy). |
| `postal_code` | string | Yes | US ZIP code (10001, ZIP+4 accepted) or Canadian postal code (M5V 2T6); the format picks the US or Canadian Flipp catalogue. |
| `query` | string | Yes | Product, brand or keyword. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "coupon_total": 3,
  "coupons": [
    {
      "coupon_id": 4889653,
      "disclaimer": "This eCoupon can be redeemed once per transaction.",
      "products": [
        {
          "name": "Weis Quality",
          "required_quantity": 1
        }
      ],
      "title": "Save $0.50"
    }
  ],
  "flyer_item_total": 43,
  "flyer_items": [
    {
      "category": "Beverages",
      "flyer_id": 8291123,
      "image_url": "https://f.wishabi.net/page_items/444328239/1797867616/extra_large.jpg",
      "item_id": 1062759976,
      "merchant": "C Town",
      "merchant_id": 2383,
      "name": "FARMLAND ORGANIC MILK",
      "original_price": null,
      "post_price_text": null,
      "pre_price_text": null,
      "price": 4.99,
      "sale_story": null,
      "valid_from": "2026-12-25T05:00:00+00:00",
      "valid_to": "2027-01-01T04:59:59+00:00"
    }
  ],
  "locale": "en-us",
  "merchant": null,
  "merchants": [
    {
      "count": 3,
      "merchant_id": 2365,
      "name": "Acme Markets"
    }
  ],
  "observed_at_ms": 1798333203369,
  "online_item_total": 49,
  "online_items": [
    {
      "image_url": "https://flipp-image-retrieval.flipp.com/api/aHR0cHM6Ly9mLndpc2hhYmkubmV0L2l0ZW0tYXNzZXRzLzIyNjQvZThmYjU2NjA2MmIxODZkNDBkMGFmNDRkMWExZjYxY2Yvb3JpZ2luYWwucG5n?...",
      "item_id": "513912",
      "merchant": "CVS Pharmacy",
      "merchant_id": 2264,
      "name": "Well Market Waffle Cones filled w Milk Choc 4.23Z",
      "original_price": 5.99,
      "price": 3.99,
      "rating": null,
      "review_count": 0
    }
  ],
  "postal_code": "10001",
  "query": "milk",
  "source_url": "https://backflipp.wishabi.com/flipp/items/search?locale=en-us&postal_code=10001&q=milk"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `flyer_items[].name` | Product title as printed in the weekly flyer. |
| `flyer_items[].price` | Advertised sale price in local currency. |
| `flyer_items[].valid_to` | Expiration date and time for the circular offer in ISO 8601 format. |
| `flyer_items[].flyer_id` | Identifier for the source flyer, which can be passed to [flipp/get-flyer](get-flyer.md). |
| `online_items[].original_price` | Regular non-sale price of the online item, or null if no markdown is listed. |
| `coupons[].title` | Discount offer or savings amount headline. |
| `coupons[].disclaimer` | Terms and usage restrictions for the digital coupon. |
| `merchants[].count` | Total number of matching deals found for the retailer in the search area. |

### Notes

- Postal codes accept standard 5-digit US ZIPs, ZIP+4 formats, and Canadian postal codes (such as M5V 2T6), which determine whether the US or Canadian store catalogue is searched.
- The API returns up to 150 items per section (flyer items, online items, and coupons); use the `limit` parameter to restrict the length of each list.
- The `merchant` filter matches retailer names as a case-insensitive and punctuation-insensitive substring.
- Use the `flyer_id` from `flyer_items[]` with [flipp/get-flyer](get-flyer.md) to load the complete weekly ad.
- Data comes from Flipp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/flipp/search-deals.json`](../../../catalog/models/flipp/search-deals.json) · Store page: https://www.sandbase.ai/model/flipp/search-deals
