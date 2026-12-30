# Kaspi.kz marketplace Product API: pricing, parameters and code examples

`kaspi-kz/product` · data API · Kaspi.kz marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaspi-kz-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaspi-kz%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the details and the city's headline price of a product whose SKU you know (from `search_products` or a kaspi.kz/shop/p/ URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaspi-kz/product", "sku": "100084905"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaspi-kz/product', {'sku': '100084905'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaspi-kz/product", {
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
	result, err := c.Run(ctx, "kaspi-kz/product", sandbase.Params{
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

Same call via the path form: `POST /v1/api/kaspi-kz/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sku` | string |  | Kaspi product id (SKU): the trailing number of a /shop/p/<slug>-<sku>/ URL, e.g. 100084905. Pattern: ^[0-9]{1,16}$.  |
| `url` | string |  | A kaspi.kz/shop/p/<slug>-<sku>/ product URL; alternative to sku.  |
| `city_id` | string |  | Kaspi city id, e.g. 750000000 (Almaty), 710000000 (Astana), 511010000 (Shymkent). Resolve names with `cities`. Defaults to Almaty. Pattern: ^[0-9]{6,12}$.  |

## Details

This API retrieves detailed catalogue metadata and city-specific pricing for a single product on Kaspi.kz. It requires either a numeric product SKU or a product URL, along with an optional Kaspi city identifier. Responses include specifications, image galleries, reviews metrics, and current buy-box offer details.

### Use cases

- Enrich internal e-commerce catalogues with Kaspi specifications, categories, and image assets.
- Track buy-box prices, bonuses, and installment terms across different regional cities.
- Monitor regional product availability and estimated delivery speed for specific SKUs.
- Display verified customer rating scores and review counts on external comparison portals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaspi-kz/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sku": "100084905"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city_id` | string | No | Kaspi city id, e.g. 750000000 (Almaty), 710000000 (Astana), 511010000 (Shymkent). Resolve names with `cities`. Defaults to Almaty. Pattern: ^[0-9]{6,12}$. |
| `sku` | string | No | Kaspi product id (SKU): the trailing number of a /shop/p/<slug>-<sku>/ URL, e.g. 100084905. Pattern: ^[0-9]{1,16}$. |
| `url` | string | No | A kaspi.kz/shop/p/<slug>-<sku>/ product URL; alternative to sku. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "available_in_city": true,
  "best_merchant_id": "15694040",
  "bonus_amount": 467,
  "brand": "ВИХРЬ",
  "category_codes": [
    "Water pumps"
  ],
  "category_id": "00763",
  "category_path": [
    "Строительство, ремонт"
  ],
  "city_id": "750000000",
  "country": "KZ",
  "created_at": "2020-01-23T08:22:09.472+00:00",
  "currency": "KZT",
  "delivery_duration": "TOMORROW",
  "description_html": "<p>🔥 Вихрь Ц-32/6 СТАНДАРТ циркуляциялық сорғысы</p><br><p>💧 Жылыту, сумен жабдықтау, кондиционерлеу және салқындату жүйелеріне арналған сенімді сорғы. Судың...",
  "descriptions": [
    {
      "html": "<p>🔥 Вихрь Ц-32/6 СТАНДАРТ циркуляциялық сорғысы</p><br><p>💧 Жылыту, сумен жабдықтау, кондиционерлеу және салқындату жүйелеріне арналған сенімді сорғы. Судың...",
      "title": "Описание"
    }
  ],
  "has_variants": false,
  "images": [
    "https://resources.cdn-kaspi.kz/img/m/p/p66/p88/187796269.?format=gallery-large"
  ],
  "key_features": [
    {
      "code": "water pumps*type",
      "values": [
        "поверхностный"
      ]
    }
  ],
  "loan_months": 24,
  "master_category_code": "Master - Water pumps",
  "max_quantity": 3,
  "monthly_installment": 2599,
  "observed_at_ms": 1798477240697,
  "price": 15590,
  "price_formatted": "15 590 ₸",
  "price_minus_bonus": 15123,
  "rating": 4.9,
  "refund_period_days": 365,
  "reviews_count": 129,
  "sale_price": 15590,
  "sku": "100084905",
  "specifications": [
    {
      "features": [
        {
          "code": "water pumps*type",
          "name": "Тип",
          "unit": null,
          "values": [
            "поверхностный"
          ]
        }
      ],
      "group_code": "Water pumps*Osnovnye harakteristiki",
      "group_name": "Основные характеристики"
    }
  ],
  "stock": 1,
  "title": "Циркуляционный насос Ц-32/6 СТАНДАРТ мощ: 40/60/90 Вт, напор - 3/5/6 м, до 50 л/мин, 2\" (1.25\") Вихрь 68/7/9",
  "url": "https://kaspi.kz/shop/p/tsirkuljatsionnyi-nasos-ts-32-6-standart-mosch-40-60-90-vt-napor---3-5-6-m-do-50-l-min-2-1-25-vihr-68-7-9-100084905/?c=750000000"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `sku` | The unique numeric product identifier on Kaspi.kz. |
| `available_in_city` | Boolean flag indicating whether at least one merchant currently sells this item in the selected city. |
| `price` | The active buy-box listing price in Kazakhstani Tenge (KZT). |
| `best_merchant_id` | The unique identifier of the merchant winning the city's buy box. |
| `delivery_duration` | Delivery timeline code for the buy box offer, such as 'TOMORROW'. |
| `monthly_installment` | Monthly payment amount in KZT calculated over the loan_months duration. |
| `specifications[].features[].values[]` | Specific attribute values listed under a specification group. |
| `rating` | Average customer rating score out of 5 stars. |
| `images[]` | Direct URLs to high-resolution product gallery images on the Kaspi CDN. |

### Notes

- You can identify the item using either a numeric `sku` or a full product `url` from Kaspi.kz.
- `city_id` defaults to Almaty (`750000000`) if omitted; resolve identifiers for other locations via [kaspi-kz/cities](cities.md).
- If a product exists in the catalogue but has no active sellers in the specified city, `available_in_city` returns `false` and city-specific pricing fields are set to `null`.
- To inspect all sellers competing on a specific product beyond the buy-box winner, query [kaspi-kz/offers](offers.md).
- Data comes from Kaspi.kz marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaspi-kz/product.json`](../../../catalog/models/kaspi-kz/product.json) · Store page: https://www.sandbase.ai/model/kaspi-kz/product
