# Hemköp List Store Offers API: pricing, parameters and code examples

`hemkop-se/list-store-offers` · data API · Hemköp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hemk-p.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hemkop-se%2Flist-store-offers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What is on offer this week at a given store.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Flist-store-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hemkop-se%2Flist-store-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hemkop-se/list-store-offers", "store_id": "4798"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hemkop-se/list-store-offers', {'store_id': '4798'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hemkop-se/list-store-offers", {
  "store_id": "4798"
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
	result, err := c.Run(ctx, "hemkop-se/list-store-offers", sandbase.Params{
		"store_id": "4798",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hemkop-se/list-store-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string |  | offline = in-store campaign products (default); online = online-store campaign products for that store.  |
| `page` | number |  | Zero-based page index; default 0. Use next_page from the previous call.  |
| `size` | number |  | Results per page; default 30.  |
| `store_id` | string | yes | Store id such as 4798. Pattern: ^[0-9]{1,8}$.  |

## Details

This API retrieves active weekly promotional offers and campaign products for a specified Hemköp store. It requires a numeric store identifier and optionally accepts a promotion channel kind to differentiate between physical store flyer campaigns and online store offers. Results include regular prices, promotional deal rules, member-specific discounts, and campaign validity dates.

### Use cases

- Display weekly circular discounts and flyer specials for a specific physical grocery store.
- Compare Klubb Hemköp loyalty club promotions against general public discount prices.
- Monitor promotion mechanics like multi-buy bundle deals, item purchase limits, and calculated savings.
- Track upcoming expiration dates for store-level grocery discounts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hemkop-se/list-store-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"store_id": "4798"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | No | offline = in-store campaign products (default); online = online-store campaign products for that store. |
| `page` | number | No | Zero-based page index; default 0. Use next_page from the previous call. |
| `size` | number | No | Results per page; default 30. |
| `store_id` | string | Yes | Store id such as 4798. Pattern: ^[0-9]{1,8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 30,
  "country": "SE",
  "currency": "SEK",
  "kind": "offline",
  "language": "sv",
  "next_page": 1,
  "observed_at_ms": 1798474473393,
  "offers_url": "https://www.hemkop.se/erbjudanden/4798",
  "page": 0,
  "page_size": 30,
  "products": [
    {
      "basket_type": "ST",
      "category_path": "skafferi/texmex/tacoskal-och-brod",
      "code": null,
      "compare_price": null,
      "compare_price_unit": null,
      "deposit_price": null,
      "display_volume": "200-320g",
      "image_url": "https://assets.axfood.se/image/upload/f_auto,t_200/07311311020599_C1N1_s02",
      "labels": [],
      "lowest_historical_price": "17,50-18,45 kr/st",
      "main_product_code": "101295571_ST",
      "manufacturer": "Santa Maria",
      "name": "Tortilla Original 8-pack",
      "online": false,
      "ordinary_compare_price": "54,69 kr",
      "ordinary_compare_price_unit": "KG",
      "out_of_stock": null,
      "price": "17,50 kr",
      "price_unit": "kr/st",
      "price_value": 17.5,
      "promotions": [
        {
          "campaign_type": "GENERAL",
          "cart_label": "10 kr/st",
          "code": "2500345736",
          "compare_price": "31,25-50,00/kg",
          "condition_label": "",
          "description": "gäller small, medium",
          "end_date": "03/01-2027",
          "lowest_historical_price": null,
          "main_product_code": "101295571_ST",
          "name": "Tortilla Original 8-pack",
          "price": 10,
          "product_codes": [
            "101295571_ST"
          ],
          "promotion_type": "MixMatchPricePromotion",
          "redeem_limit": 5,
          "redeem_limit_label": "Max 5 köp",
          "reward_label": "10,00",
          "save_price": "Spara 6,56-7,50 kr",
          "start_date": "28/12-2027",
          "text_label": "",
          "valid_until_ms": 1799017199000
        }
      ],
      "savings_amount": null,
      "url": "https://www.hemkop.se/produkt/tortilla-original-8-pack-101295571_ST"
    }
  ],
  "store_id": "4798",
  "total_pages": 3,
  "total_results": 74
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].name` | Display name of the promotional product. |
| `products[].price_value` | Ordinary retail price before promotions as a numeric float in SEK. |
| `products[].promotions[].campaign_type` | Eligibility type for the campaign, such as GENERAL for all shoppers or LOYALTY for Klubb Hemköp members. |
| `products[].promotions[].cart_label` | Summary text of the offer condition and price, such as '10 kr/st' or '3 för 39 kr'. |
| `products[].promotions[].save_price` | Text describing the estimated monetary savings, such as 'Spara 8,95 kr'. |
| `products[].promotions[].redeem_limit` | Maximum number of units allowed per purchase at the promotional price, or null if no limit applies. |
| `products[].promotions[].valid_until_ms` | Campaign expiration date represented as a Unix epoch timestamp in milliseconds. |
| `next_page` | Zero-based index of the subsequent page of results, or null when the last page is reached. |
| `total_results` | Total number of campaign products available for the requested store and channel. |

### Notes

- Set the `kind` parameter to 'offline' for physical store flyer campaigns (default) or 'online' for e-commerce catalog offers.
- Pagination is zero-based; supply the integer returned in `next_page` into the `page` request parameter to load the next set of items.
- Store identifiers for `store_id` can be retrieved using [hemkop-se/search-stores](search-stores.md) or [hemkop-se/get-store](get-store.md).
- Data comes from Hemköp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hemkop-se/list-store-offers.json`](../../../catalog/models/hemkop-se/list-store-offers.json) · Store page: https://www.sandbase.ai/model/hemkop-se/list-store-offers
