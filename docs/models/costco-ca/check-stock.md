# Costco Canada Item Availability API: pricing, parameters and code examples

`costco-ca/check-stock` · data API · Costco Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/costco-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=costco-ca%2Fcheck-stock#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Is this item in stock near a Canadian postal code or at a given Costco, when would it arrive, and what does the warehouse charge.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=costco-ca%2Fcheck-stock#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=costco-ca%2Fcheck-stock#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "costco-ca/check-stock", "item_number": "4272377"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('costco-ca/check-stock', {'item_number': '4272377'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("costco-ca/check-stock", {
  "item_number": "4272377"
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
	result, err := c.Run(ctx, "costco-ca/check-stock", sandbase.Params{
		"item_number": "4272377",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/costco-ca/check-stock` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `item_number` | string | yes | e.g. 4272377; not the product number in the page address.  |
| `postal_code` | string |  | Full Canadian postal code, e.g. M4V 2H7. Adds delivery, and the nearest warehouses unless warehouse_ids is given.  |
| `warehouse_ids` | array |  | Warehouses to check instead of the nearest ones.  |
| `nearby_warehouses` | number |  | How many of the nearest warehouses to check. Default 5; 0 for delivery only.  |

## Details

Returns online delivery availability, estimated delivery dates, and localized warehouse inventory for a specific item sold by Costco Canada. The request requires a Costco item number and a Canadian postal code or an explicit list of warehouse IDs.

### Use cases

- Verify whether a product can be delivered to a specific Canadian postal code and check its estimated delivery date.
- Compare the online retail price of an item against in-store prices at nearby physical warehouses.
- Check real-time stock status across multiple Costco warehouse locations within driving distance.
- Monitor inventory for a specific product at chosen warehouse locations using explicit warehouse IDs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/costco-ca/check-stock" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_number": "4272377", "postal_code": "M4V 2H7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_number` | string | Yes | e.g. 4272377; not the product number in the page address. |
| `nearby_warehouses` | number | No | How many of the nearest warehouses to check. Default 5; 0 for delivery only. |
| `postal_code` | string | No | Full Canadian postal code, e.g. M4V 2H7. Adds delivery, and the nearest warehouses unless warehouse_ids is given. |
| `warehouse_ids` | array<string> | No | Warehouses to check instead of the nearest ones. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "CAD",
  "delivery": {
    "discount": null,
    "eco_fee_at_checkout": 0,
    "eco_fee_included": 0,
    "estimated_delivery_date": "2027-01-02",
    "offers": [],
    "postal_code": "M4V 2H7",
    "price": 54.99,
    "province": "ON",
    "regular_price": null,
    "status": "in_stock"
  },
  "item_number": "4272377",
  "members_only_price": false,
  "observed_at_ms": 1798477492813,
  "options": [],
  "product_id": "4000145876",
  "title": "Kirkland Signature Organic Breakfast Blend Fair Trade Coffee K-Cup Pods, 120-count",
  "url": "https://www.costco.ca/p/-/4000145876",
  "warehouse_count": 5,
  "warehouses": [
    {
      "address": "42 OVERLEA BLVD",
      "city": "TORONTO",
      "discount": null,
      "distance_km": 5.1,
      "eco_fee_at_checkout": 0,
      "eco_fee_included": 0,
      "name": "Thorncliffe Park",
      "offers": [],
      "postal_code": "M4H 1B6",
      "price": 49.99,
      "province": "ON",
      "regular_price": null,
      "status": "in_stock",
      "warehouse_id": "1316"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_number` | The unique product inventory item number assigned by Costco Canada. |
| `delivery.status` | Stock status for online shipping to the specified postal code, such as 'in_stock'. |
| `delivery.price` | The online purchase price for delivery in Canadian dollars (CAD). |
| `delivery.estimated_delivery_date` | Estimated arrival date for home delivery in YYYY-MM-DD format. |
| `warehouses[].warehouse_id` | Unique string identifier for the Costco warehouse location. |
| `warehouses[].name` | Name of the warehouse branch. |
| `warehouses[].distance_km` | Distance from the query postal code to the warehouse in kilometers. |
| `warehouses[].price` | In-store price at that physical warehouse location in Canadian dollars (CAD). |
| `warehouses[].status` | Inventory status at the specified warehouse location, such as 'in_stock'. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the stock and price data were recorded. |

### Notes

- The `item_number` must be obtained from [costco-ca/search-products](search-products.md) or [costco-ca/get-product](get-product.md), and is distinct from the web page URL product ID.
- Provide `postal_code` to query the nearest warehouses by distance; set `nearby_warehouses` to 0 if you only need delivery data.
- Supplying `warehouse_ids` overrides automatic nearest-warehouse selection and restricts the inventory check to the specified IDs, which can be retrieved using [costco-ca/find-warehouses](find-warehouses.md).
- Data comes from Costco Canada and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/costco-ca/check-stock.json`](../../../catalog/models/costco-ca/check-stock.json) · Store page: https://www.sandbase.ai/model/costco-ca/check-stock
