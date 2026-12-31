# Rakuten Ichiba Product Search API: pricing, parameters and code examples

`rakuten-jp/search` · data API · Rakuten Ichiba · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rakuten-ichiba.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rakuten-jp%2Fsearch#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Search Rakuten Ichiba, Japan's largest online mall, by keyword or JAN code: products with tax-included yen price and price range across variants, shipping cost and free-shipping flag, delivery estimate, points, rating…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rakuten-jp%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rakuten-jp%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rakuten-jp/search", "q": "ロードバイク"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rakuten-jp/search', {'q': 'ロードバイク'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rakuten-jp/search", {
  "q": "ロードバイク"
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
	result, err := c.Run(ctx, "rakuten-jp/search", sandbase.Params{
		"q": "ロードバイク",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rakuten-jp/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string | yes | Search text, up to 500 characters: a product name, brand or JAN code, in Japanese or English, such as ロードバイク.  |
| `page` | number |  | Results page, from 1, about 45 products each. Sorts other than best_match and newest reach 9 pages.  |
| `rating` | string |  | Lowest average review score.  |
| `sort_by` | string |  | Order of results.  |
| `store_id` | string |  | Shop id (seller.id of a result), to search one shop.  |
| `condition` | string |  | used keeps only used products.  |
| `price_max` | number |  | Highest tax-included price in yen.  |
| `price_min` | number |  | Lowest tax-included price in yen.  |
| `category_id` | string |  | Rakuten genre id from the categories of an earlier response, such as 560271.  |
| `attribute_ids` | string |  | One filter option value from the filters of an earlier response, such as 1000886.  |
| `is_free_shipping` | boolean |  | true keeps products that ship free.  |
| `excluded_keywords` | string |  | Words results must not contain, space-separated, up to 200 characters.  |
| `is_next_day_delivery` | boolean |  | true keeps products marked for next-day delivery. Not with the price-with-shipping sorts.  |

## Details

The Rakuten Ichiba Search API queries products across Rakuten Ichiba using keywords, product names, or JAN codes. It returns product listings with Japanese yen pricing, shipping details, merchant data, ratings, review counts, and available facet filters. Results can be narrowed using parameters such as price thresholds, store IDs, categories, and condition flags.

### Use cases

- Track competitor pricing and point reward promotions for specific JAN codes across Rakuten sellers.
- Monitor merchant inventory and shipping terms for specific cycling or electronics brands.
- Build a Japanese e-commerce aggregator that filters products by free shipping and minimum customer review scores.
- Identify available genre and attribute IDs from initial searches to construct drill-down product navigation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rakuten-jp/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"q": "ロードバイク"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `q` | string | Yes | Search text, up to 500 characters: a product name, brand or JAN code, in Japanese or English, such as ロードバイク. |
| `sort_by` | string | No | Order of results. |
| `category_id` | string | No | Rakuten genre id from the categories of an earlier response, such as 560271. |
| `attribute_ids` | string | No | One filter option value from the filters of an earlier response, such as 1000886. |
| `store_id` | string | No | Shop id (seller.id of a result), to search one shop. |
| `price_min` | number | No | Lowest tax-included price in yen. |
| `price_max` | number | No | Highest tax-included price in yen. |
| `rating` | string | No | Lowest average review score. |
| `is_free_shipping` | boolean | No | true keeps products that ship free. |
| `is_next_day_delivery` | boolean | No | true keeps products marked for next-day delivery. Not with the price-with-shipping sorts. |
| `condition` | string | No | used keeps only used products. |
| `excluded_keywords` | string | No | Words results must not contain, space-separated, up to 200 characters. |
| `page` | number | No | Results page, from 1, about 45 products each. Sorts other than best_match and newest reach 9 pages. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "count": 143964,
      "id": "101070",
      "name": "スポーツ・アウトドア"
    }
  ],
  "filters": [
    {
      "id": "1000094",
      "name": "ブランド",
      "options": [
        {
          "count": 46118,
          "is_selected": false,
          "name": "サンコーインダストリー",
          "value": "1047441"
        }
      ],
      "parameter": "attribute_ids"
    }
  ],
  "has_next_page": true,
  "page": 1,
  "products": [
    {
      "category_ids": [
        "101070"
      ],
      "currency": "JPY",
      "delivery": "1〜3営業日以内に発送予定(休業日を除く)",
      "extracted_price": 24800,
      "has_variants": true,
      "is_free_shipping": true,
      "is_hometown_tax": false,
      "is_sponsored": true,
      "is_used": false,
      "item_id": "10000005",
      "link": "https://item.rakuten.co.jp/21technology/cl27-1/",
      "points": 225,
      "position": 1,
      "price_range": {
        "max": 24800,
        "min": 24800
      },
      "product_id": "21technology/cl27-1",
      "rating": 4.29,
      "reviews": 2980,
      "seller": {
        "code": "21technology",
        "id": "275212",
        "link": "https://www.rakuten.co.jp/21technology/",
        "name": "21テクノロジー"
      },
      "shipping_cost": 0,
      "thumbnail": "https://thumbnail.image.rakuten.co.jp/@0_mall/21technology/cabinet/sku/r/700c_main_0326.jpg",
      "title": "【12/30〜1/3限定 ポイント5倍対象 最大36倍】【最短当日出荷】【防犯登録代行】 ロードバイク シマノ14段変速搭載 700×28c |軽量 自転車 本体 ドロップハンドル 補助ブレーキ アウトドア スポーツ ギフト 送料無料 【700C】",
      "variant_id": "8740"
    }
  ],
  "total_results": 296771
}
```

### Response fields

| Field | Meaning |
|---|---|
| `products[].extracted_price` | Tax-included product price expressed in Japanese yen (JPY). |
| `products[].price_range` | Object containing the minimum and maximum tax-included yen prices across all product variants. |
| `products[].is_sponsored` | Boolean flag indicating whether the product listing is a paid advertisement. |
| `products[].seller.id` | Unique numeric identifier string for the merchant shop, usable as the store_id request parameter. |
| `products[].points` | Number of Rakuten loyalty points earned on the purchase. |
| `categories[].id` | Rakuten genre ID string that can be supplied to category_id in subsequent queries. |
| `filters[].options[].value` | Filter attribute value string that can be passed to the attribute_ids request parameter. |
| `has_next_page` | Boolean indicating whether an additional page of results exists beyond the current page. |

### Notes

- Search text in q supports product titles, brands, or JAN codes in Japanese or English up to 500 characters.
- Each page returns approximately 45 products, and sorts other than best_match or newest are capped at 9 pages.
- The is_next_day_delivery parameter cannot be combined with price sorts that include shipping costs.
- Data comes from Rakuten Ichiba and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rakuten-jp/search.json`](../../../catalog/models/rakuten-jp/search.json) · Store page: https://www.sandbase.ai/model/rakuten-jp/search
