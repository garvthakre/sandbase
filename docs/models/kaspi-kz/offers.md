# Kaspi.kz marketplace Offers API: pricing, parameters and code examples

`kaspi-kz/offers` · data API · Kaspi.kz marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaspi-kz-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaspi-kz%2Foffers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare seller prices, discounts (price minus bonus) and bonuses for an exact product in a Kaspi city.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Foffers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Foffers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaspi-kz/offers", "sku": "100084905"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaspi-kz/offers', {'sku': '100084905'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaspi-kz/offers", {
  "sku": "100084905"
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
	result, err := c.Run(ctx, "kaspi-kz/offers", sandbase.Params{
		"sku": "100084905",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaspi-kz/offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string | yes | Kaspi product id (SKU): the trailing number of a /shop/p/<slug>-<sku>/ URL, e.g. 100084905. Pattern: ^[0-9]{1,16}$.  |
| `page` | number |  | 0-based page; defaults to 0.  |
| `limit` | number |  | Offers per page; defaults to 10.  |
| `city_id` | string |  | Kaspi city id, e.g. 750000000 (Almaty), 710000000 (Astana), 511010000 (Shymkent). Resolve names with `cities`. Defaults to Almaty. Pattern: ^[0-9]{6,12}$.  |
| `zone_id` | string |  | Optional delivery zone filter, e.g. Magnum_ZONE1 (what the Almaty page sends). Omit for all sellers in the city. Pattern: ^[A-Za-z0-9_-]{1,64}$.  |

## Details

This API returns active seller offers for a specific Kaspi SKU in a chosen city, sorted by price. It provides merchant pricing, net prices after Kaspi bonuses, installment terms, delivery options, and merchant ratings. Requests require a Kaspi product SKU and accept optional parameters for city, zone, and pagination.

### Use cases

- Track competing merchant prices and buy-box winners for an exact SKU in a specific city.
- Compare effective customer costs by calculating the difference between list price and Kaspi bonus rewards.
- Identify which sellers offer fast delivery options, such as postomats or two-day home delivery.
- Monitor seller financing availability, including maximum interest-free installment months.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaspi-kz/offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku": "100084905"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city_id` | string | No | Kaspi city id, e.g. 750000000 (Almaty), 710000000 (Astana), 511010000 (Shymkent). Resolve names with `cities`. Defaults to Almaty. Pattern: ^[0-9]{6,12}$. |
| `limit` | number | No | Offers per page; defaults to 10. |
| `page` | number | No | 0-based page; defaults to 0. |
| `sku` | string | Yes | Kaspi product id (SKU): the trailing number of a /shop/p/<slug>-<sku>/ URL, e.g. 100084905. Pattern: ^[0-9]{1,16}$. |
| `zone_id` | string | No | Optional delivery zone filter, e.g. Magnum_ZONE1 (what the Almaty page sends). Omit for all sellers in the city. Pattern: ^[A-Za-z0-9_-]{1,64}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "badges": [
    {
      "bonus_amount": null,
      "code": "0024_111226_311226_BADGE_DEF",
      "loan_months": 24,
      "type": "LOAN"
    }
  ],
  "best_bonus_amount": 467,
  "best_merchant_id": "3721006",
  "best_price": 15590,
  "best_price_minus_bonus": 15123,
  "city_id": "750000000",
  "count": 10,
  "country": "KZ",
  "currency": "KZT",
  "delivery_duration_counts": [
    {
      "count": 25,
      "duration": "OTHER"
    }
  ],
  "limit": 10,
  "max_interest_free_months": 24,
  "next_page": 1,
  "observed_at_ms": 1798473998023,
  "offers": [
    {
      "badges": [
        {
          "bonus_amount": null,
          "code": "0024_111226_311226_BADGE_DEF",
          "loan_months": 24,
          "type": "LOAN"
        }
      ],
      "bonus_amount": 467,
      "brand_official_partner": null,
      "delivery_date": "2027-01-02T18:00:00.000+00:00",
      "delivery_duration": "TILL_2_DAYS",
      "delivery_options": [
        {
          "cost": null,
          "date": "2027-01-02T18:00:00.000+00:00",
          "days": 4,
          "inter_city": false,
          "kaspi_delivery": true,
          "type": "POSTOMAT"
        }
      ],
      "delivery_type": "TO_DOOR",
      "kaspi_delivery": true,
      "loan_months": 24,
      "merchant_id": "3721006",
      "merchant_name": "PATRIOT-KZ",
      "merchant_rating": 5,
      "merchant_reviews_count": 23380,
      "merchant_sku": "68/7/9",
      "merchant_url": "https://kaspi.kz/shop/m/3721006/products",
      "preorder": 0,
      "price": 15590,
      "price_minus_bonus": 15123,
      "title": "Циркуляционный насос Ц-32/6 СТАНДАРТ Вихрь, шт"
    }
  ],
  "page": 0,
  "sku": "100084905",
  "sort": "PRICE",
  "total": 25,
  "zone_id": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `best_price` | The lowest available price for the SKU in the selected city, in Kazakhstani Tenge (KZT). |
| `best_price_minus_bonus` | The lowest price reduced by the Kaspi bonus amount. |
| `total` | Total count of active merchant offers available for this SKU in the specified city. |
| `offers[].merchant_id` | Identifier of the selling merchant on Kaspi. |
| `offers[].price` | List price offered by the specific merchant, in KZT. |
| `offers[].bonus_amount` | Amount of Kaspi bonuses awarded to the customer for this offer, in KZT. |
| `offers[].loan_months` | Maximum duration of interest-free loan installments offered for this purchase, in months. |
| `offers[].merchant_rating` | Seller rating on a 1 to 5 scale based on customer reviews. |
| `offers[].delivery_options[].date` | Estimated arrival date and time for the delivery option in ISO 8601 format. |
| `offers[].delivery_options[].type` | Delivery fulfillment method, such as TO_DOOR or POSTOMAT. |

### Notes

- City identifiers default to Almaty (750000000) and can be resolved using [kaspi-kz/cities](cities.md).
- Pagination uses zero-based indexing via `page` alongside `limit`, returning the index of the following page in `next_page`.
- Unknown SKUs return a not_found error, whereas valid SKUs with no active merchants in the specified city return a `total` of 0.
- Full product metadata, descriptions, and specifications for a SKU can be obtained using [kaspi-kz/product](product.md).
- Data comes from Kaspi.kz marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaspi-kz/offers.json`](../../../catalog/models/kaspi-kz/offers.json) · Store page: https://www.sandbase.ai/model/kaspi-kz/offers
