# Apple Store Product Availability API: pricing, parameters and code examples

`apple/product-availability` · data API · Apple Store · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-store.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apple%2Fproduct-availability#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Answering 'is the iPhone Duo in stock near 94030', 'where can I pick up a MacBook Air today', or 'when would it arrive' for the US Apple online store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fproduct-availability#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apple%2Fproduct-availability#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apple/product-availability", "zip": "94030"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apple/product-availability', {'zip': '94030'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apple/product-availability", {
  "zip": "94030"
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
	result, err := c.Run(ctx, "apple/product-availability", sandbase.Params{
		"zip": "94030",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apple/product-availability` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string | yes | US 5-digit zip code (ZIP+4 accepted). Pattern: ^[0-9]{5}(-[0-9]{4})?$.  |
| `parts` | array |  | Part numbers to check instead of product, e.g. from product_search.  |
| `carrier` | string |  | iPhone carrier variant to keep. Apple sells each iPhone configuration under a different part number per carrier; unlocked (default) is the SIM-free one. Ignored for products without carrier variants.  |
| `product` | string |  | What to look up: a product name ("iPhone Duo", "iphone 18 pro max 256gb black", "ipad air 13 inch", "apple watch ultra"), a US buy-page URL (https://www.apple.com/shop/buy-iphone/iphone-duo, optionally with a…  |

## Details

Returns in-store pickup status and direct delivery estimates for Apple products at US retail locations near a specified postal code. It accepts a target 5-digit ZIP code alongside a product name, Apple buy-page URL, or a list of specific part numbers. The response details nearby store locations, pickup timeframes per configuration, and available courier or shipping methods.

### Use cases

- Check same-day pickup availability for a specific iPhone configuration across Apple Stores near a user's ZIP code.
- Display estimated delivery dates and courier delivery options for online shoppers at checkout.
- Find the closest retail store with immediate stock when a specific item is sold out at primary locations.
- Compare local in-store inventory levels against online order turnaround times for Apple hardware.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apple/product-availability" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product": "iPhone Duo", "zip": "94030"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `carrier` | string | No | iPhone carrier variant to keep. Apple sells each iPhone configuration under a different part number per carrier; unlocked (default) is the SIM-free one. Ignored for products without carrier variants. |
| `parts` | array<string> | No | Part numbers to check instead of product, e.g. from product_search. |
| `product` | string | No | What to look up: a product name ("iPhone Duo", "iphone 18 pro max 256gb black", "ipad air 13 inch", "apple watch ultra"), a US buy-page URL (https://www.apple.com/shop/buy-iphone/iphone-duo, optionally with a configuration segment), an apple.com/shop/product URL, or a part number such as MK1F4LL/A. Words after the family name narrow by model, color and storage. |
| `zip` | string | Yes | US 5-digit zip code (ZIP+4 accepted). Pattern: ^[0-9]{5}(-[0-9]{4})?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "family": {
    "line": "iphone",
    "slug": "iphone-duo",
    "url": "https://www.apple.com/shop/buy-iphone/iphone-duo"
  },
  "in_stock_nearby": true,
  "items": [
    {
      "attributes": {
        "color": "Night Sky",
        "storage": "256GB"
      },
      "carrier": "unlocked",
      "color": "Night Sky",
      "delivery": {
        "buyable": true,
        "headline": "Order by 10:15 a.m.",
        "options": [
          {
            "cost": "$9.00",
            "date": "Today from Store 11a.m. to 1p.m.",
            "method": "Scheduled Courier Delivery"
          }
        ],
        "type": "delivery"
      },
      "model": null,
      "name": "iPhone Duo 256GB Night Sky",
      "nearest_pickup": {
        "distance_miles": 6.87,
        "name": "Hillsdale",
        "quote": "Available Today",
        "store_number": "R231"
      },
      "part_number": "MK1F4LL/A",
      "pickup_offered": true,
      "price_usd": 1999,
      "storage": "256GB",
      "stores_with_pickup_today": 12
    }
  ],
  "notices": [],
  "observed_at_ms": 1798477214345,
  "product": "iPhone Duo",
  "store_search": "ok",
  "stores": [
    {
      "address": {
        "city": "San Mateo",
        "line2": "Suite K03",
        "postal_code": "94403",
        "state": "CA",
        "street": "60 31st Avenue"
      },
      "distance_miles": 6.87,
      "distance_text": "6.87 mi",
      "hours": [
        {
          "days": "Sun",
          "times": "11:00 AM-7:00 PM"
        }
      ],
      "latitude": 37.5389,
      "longitude": -122.3018,
      "name": "Hillsdale",
      "phone": "650-645 4800",
      "pickup": [
        {
          "part_number": "MK1F4LL/A",
          "quote": "Available Today",
          "status": "available",
          "store_quote": "Today at Apple Hillsdale",
          "title": "iPhone Duo 256GB Night Sky"
        }
      ],
      "store_number": "R231",
      "url": "https://www.apple.com/retail/hillsdale"
    }
  ],
  "zip": "94030"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `in_stock_nearby` | Boolean indicating whether at least one configuration of the requested product is available for pickup at nearby stores. |
| `items[].part_number` | The Apple SKU or part number for the specific product configuration, such as MK1F4LL/A. |
| `items[].delivery.options[].method` | The shipping or courier service tier available for home delivery to the given ZIP code. |
| `items[].nearest_pickup.distance_miles` | Distance in miles to the nearest store offering pickup for that specific item configuration. |
| `items[].stores_with_pickup_today` | Total count of nearby retail stores that have the item ready for same-day pickup. |
| `stores[].store_number` | The unique Apple retail store identifier, prefixed with an R, such as R231. |
| `stores[].hours[].times` | Operating hours of the retail store for the specified day grouping. |
| `stores[].pickup[].status` | Current pickup availability state for the specific part at that store, typically 'available' or 'unavailable'. |

### Notes

- The zip parameter requires a 5-digit US ZIP code or ZIP+4 format matching ^[0-9]{5}(-[0-9]{4})?$.
- Product queries resolve to unlocked models by default, but carrier-specific part numbers can be targeted using the carrier parameter.
- To query exact SKUs rather than family names or URLs, pass an array of part numbers obtained via [apple/product-search](product-search.md) to the parts parameter.
- Product lookups using natural language text resolve up to 40 matching configuration part numbers.
- Data comes from Apple Store and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apple/product-availability.json`](../../../catalog/models/apple/product-availability.json) · Store page: https://www.sandbase.ai/model/apple/product-availability
