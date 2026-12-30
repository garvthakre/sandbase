# idealo Germany Lookup Items API: pricing, parameters and code examples

`idealo-de/lookup-items` · data API · idealo Germany · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/idealo-germany.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=idealo-de%2Flookup-items#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Refresh prices for several known product ids or offer keys in one call.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Flookup-items#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Flookup-items#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "idealo-de/lookup-items", "product_ids": ["6086249"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('idealo-de/lookup-items', {'product_ids': ['6086249']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("idealo-de/lookup-items", {
  "product_ids": [
    "6086249"
  ]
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
	result, err := c.Run(ctx, "idealo-de/lookup-items", sandbase.Params{
		"product_ids": []any{"6086249"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/idealo-de/lookup-items` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `offer_keys` | array |  | Offer keys.  |
| `product_ids` | array |  | Product ids.  |

## Details

The idealo Germany Lookup Items API returns summary tiles for up to 20 products or specific offers in a single batch request. It accepts arrays of idealo product IDs and offer keys, returning the lowest available price, merchant information, and total offer count for each item found. Any requested IDs or keys that do not match existing records are listed in the missing array.

### Use cases

- Refreshing the lowest market prices and merchant names for a tracked catalog of product IDs.
- Validating whether specific offer keys are still active and retrieving their current prices.
- Monitoring competitor pricing and shipping costs across multiple inventory items in one call.
- Updating basic product card metadata, including ratings and offer counts, without querying each product individually.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/idealo-de/lookup-items" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_ids": ["6086249"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offer_keys` | array<string> | No | Offer keys. |
| `product_ids` | array<string> | No | Product ids. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "DE",
  "currency": "EUR",
  "items": [
    {
      "base_price_formatted": "799,90 €/Liter",
      "category_id": "8694",
      "characteristics": [
        "Eau de Parfum für Männer (EdP)"
      ],
      "delivery_information": null,
      "delivery_status": null,
      "id": "6086249",
      "image_url": "https://cdn.idealo.com/folder/Product/6086/2/6086249/s1_produktbild_mittelgross/dior-sauvage-eau-de-parfum-100ml.jpg",
      "last_updated": null,
      "main_product_id": "6029546",
      "offer_count": 11,
      "offer_key": "a42480c2675a5a353a39866977c0c75d",
      "price_amount": 79.99,
      "price_formatted": "79,99 €",
      "rating_percent": 90,
      "review_count": 100,
      "shipping_costs": "0,00 €",
      "shipping_free": false,
      "shop_id": "335019",
      "shop_name": "teorant.de",
      "shop_url": null,
      "subheading": null,
      "test_rating": null,
      "title": "Dior Sauvage Eau de Parfum (100ml)",
      "type": "PRODUCT",
      "url": "https://www.idealo.de/preisvergleich/OffersOfProduct/6086249_-sauvage-eau-de-parfum-100ml-dior.html",
      "used_only": false
    }
  ],
  "missing": [],
  "observed_at_ms": 1798477169388,
  "requested": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO country code for the marketplace, such as DE. |
| `currency` | Three-letter currency code for all returned price values, such as EUR. |
| `items[].id` | Unique idealo identifier for the matched product. |
| `items[].title` | Full display name of the product, including variant or volume details. |
| `items[].price_amount` | Cheapest available price for the item as a floating-point number in EUR. |
| `items[].offer_count` | Total number of merchant offers currently listed on idealo for this product. |
| `items[].shop_name` | Name of the merchant currently providing the cheapest price. |
| `items[].shipping_costs` | Formatted shipping cost string for the cheapest offer, such as '0,00 €'. |
| `missing` | Array containing any requested product IDs or offer keys that were not found. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |

### Notes

- A single batch request accepts up to 20 identifiers distributed across the product_ids and offer_keys arrays.
- Unrecognized identifiers are not treated as errors; they are returned in the missing array while valid items are returned in the items array.
- To discover IDs initially, use [idealo-de/search-products](search-products.md), or use [idealo-de/product-offers](product-offers.md) to retrieve the complete list of merchants selling a specific item.
- Data comes from idealo Germany and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/idealo-de/lookup-items.json`](../../../catalog/models/idealo-de/lookup-items.json) · Store page: https://www.sandbase.ai/model/idealo-de/lookup-items
