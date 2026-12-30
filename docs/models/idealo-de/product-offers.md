# idealo Germany Product Offers API: pricing, parameters and code examples

`idealo-de/product-offers` · data API · idealo Germany · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/idealo-germany.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=idealo-de%2Fproduct-offers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_products or product, to see every merchant's price and shipping for a product id, or to find a specific merchant's (shop_id) offer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Fproduct-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=idealo-de%2Fproduct-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "idealo-de/product-offers", "product_id": "6086249"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('idealo-de/product-offers', {'product_id': '6086249'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("idealo-de/product-offers", {
  "product_id": "6086249"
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
	result, err := c.Run(ctx, "idealo-de/product-offers", sandbase.Params{
		"product_id": "6086249",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/idealo-de/product-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted idealo.de OffersOfProduct URL instead of product_id.  |
| `sort` | string |  | price: by offer price (idealo default); total_price: by price including shipping; base_price: by unit price.  |
| `offset` | number |  | Offer offset (multiples of 20). Use next_offset from the previous page; an offset past the end of the list is refused (idealo would repeat the first page).  |
| `shop_id` | string |  | Keep only offers of this merchant, e.g. 25962 for parfumdreams.de. Pages from offset on are read until the merchant shows up (within the time budget); not_found when none of the remaining offers is from that shop.…  |
| `condition` | string |  | new: idealo's default list of new offers; used: the "B-Ware & Gebraucht" list; any: new offers followed by used ones, one offset space (offsets below the new total read new offers). Each offer carries its condition.  |
| `product_id` | string |  | Numeric idealo product id (item.id of a PRODUCT tile), e.g. 6086249. A 32-hex OFFER tile id is an offer key, not a product: it is refused with a pointer to lookup_items offer_keys. Pattern:…  |
| `only_available` | boolean |  | Only offers idealo marks as available (includeFilters=64).  |

## Details

This API retrieves all merchant offers and price comparison data for a specific product on idealo Germany. It requires an idealo numeric product ID or product offer URL and returns itemized listings including shop names, item condition, base prices, shipping costs, and delivery estimates. You can optionally filter results by merchant, availability, condition, or sort criteria.

### Use cases

- Find the lowest total price for a product across all German merchants including shipping.
- Check stock availability and delivery timelines across different retailers for a specific item.
- Monitor whether a specific merchant (by shop_id) is currently listing an offer for a product.
- Compare unit pricing (base price) and carrier options across sellers for consumer goods.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/idealo-de/product-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product_id": "6086249"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `condition` | string | No | new: idealo's default list of new offers; used: the "B-Ware & Gebraucht" list; any: new offers followed by used ones, one offset space (offsets below the new total read new offers). Each offer carries its condition. |
| `offset` | number | No | Offer offset (multiples of 20). Use next_offset from the previous page; an offset past the end of the list is refused (idealo would repeat the first page). |
| `only_available` | boolean | No | Only offers idealo marks as available (includeFilters=64). |
| `product_id` | string | No | Numeric idealo product id (item.id of a PRODUCT tile), e.g. 6086249. A 32-hex OFFER tile id is an offer key, not a product: it is refused with a pointer to lookup_items offer_keys. Pattern: ^([0-9]{1,12}/[0-9a-fA-F]{32})$. |
| `shop_id` | string | No | Keep only offers of this merchant, e.g. 25962 for parfumdreams.de. Pages from offset on are read until the merchant shows up (within the time budget); not_found when none of the remaining offers is from that shop. Pattern: ^[0-9]{1,10}$. |
| `sort` | string | No | price: by offer price (idealo default); total_price: by price including shipping; base_price: by unit price. |
| `url` | string | No | A pasted idealo.de OffersOfProduct URL instead of product_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "condition": "new",
  "country": "DE",
  "currency": "EUR",
  "next_offset": null,
  "observed_at_ms": 1798477167756,
  "offers": [
    {
      "base_price_formatted": "799,90 €/Liter",
      "carriers": [
        "DHL"
      ],
      "category_id": "8694",
      "condition": "new",
      "delivery": "bis Do. 31.12.",
      "delivery_time": "Mi. 30.12.–Do. 31.12.2026",
      "free_shipping_from": null,
      "leadout_url": "https://www.idealo.de/relocator/relocate?categoryId=8694&offerKey=a42480c2675a5a353a39866977c0c75d&pos=1&price=79.99&productid=6086249&sid=335019&type=offer",
      "offer_key": "a42480c2675a5a353a39866977c0c75d",
      "position": 0,
      "price_amount": 79.99,
      "price_formatted": "79,99 €",
      "shop_id": "335019",
      "shop_name": "teorant.de",
      "title": "Dior Sauvage Eau de Parfum 100 ml",
      "total_price_amount": 79.99,
      "total_price_formatted": "79,99 € inkl. Versand",
      "variant_name": "Dior Sauvage Eau de Parfum (100ml)",
      "variant_product_id": "6086249"
    }
  ],
  "offset": 0,
  "only_available": false,
  "page_offer_count": 11,
  "product_id": "6086249",
  "shop_id": null,
  "sort": "price",
  "source_url": "https://www.idealo.de/offerpage/offerlist/product/6086249/start/0/sort/default?includeFilters=0&excludeFilters=0",
  "total_offer_count": 11
}
```

### Response fields

| Field | Meaning |
|---|---|
| `offers[].offer_key` | Unique 32-character hexadecimal identifier for the specific merchant offer. |
| `offers[].shop_name` | The display name of the selling merchant. |
| `offers[].shop_id` | Numeric identifier representing the merchant on idealo. |
| `offers[].price_amount` | The item price in EUR excluding shipping fees. |
| `offers[].total_price_amount` | The final checkout price in EUR including standard shipping. |
| `offers[].base_price_formatted` | Normalized unit price string, such as price per liter or kilogram. |
| `offers[].delivery_time` | Estimated delivery window or date string provided by the merchant. |
| `offers[].carriers[]` | Shipping courier services handling fulfillment, such as DHL or Hermes. |
| `offers[].leadout_url` | Direct redirection link forwarding to the merchant's checkout page. |
| `next_offset` | Numeric offset for fetching the next page of 20 offers, or null if no further pages exist. |

### Notes

- Provide a numeric `product_id` obtained from [idealo-de/search-products](search-products.md) or [idealo-de/product](product.md); 32-character hex offer keys are rejected.
- Pagination uses `offset` in increments of 20; supply the value returned in `next_offset` to read subsequent pages.
- Setting `shop_id` automatically scans through paginated results until that merchant's offer is found, returning `not_found` if the merchant does not list the item.
- If the selected `condition` list has no offers but alternatives exist, the response returns `not_found` along with the count of the other list.
- Data comes from idealo Germany and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/idealo-de/product-offers.json`](../../../catalog/models/idealo-de/product-offers.json) · Store page: https://www.sandbase.ai/model/idealo-de/product-offers
