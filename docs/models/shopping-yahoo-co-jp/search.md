# Yahoo! Shopping Japan Product Search API: pricing, parameters and code examples

`shopping-yahoo-co-jp/search` · data API · Yahoo! Shopping Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-shopping-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=shopping-yahoo-co-jp%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find products, compare prices or check availability on Yahoo!

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=shopping-yahoo-co-jp%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=shopping-yahoo-co-jp%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "shopping-yahoo-co-jp/search", "query": "ロードバイク"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('shopping-yahoo-co-jp/search', {'query': 'ロードバイク'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("shopping-yahoo-co-jp/search", {
  "query": "ロードバイク"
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
	result, err := c.Run(ctx, "shopping-yahoo-co-jp/search", sandbase.Params{
		"query": "ロードバイク",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/shopping-yahoo-co-jp/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page; 30 organic results per page plus sponsored rows. Use next_page from the previous call.  |
| `sort` | string |  | Sort.  |
| `query` | string | yes | Keywords, Japanese or Latin (e.g. ロードバイク, iPhone 15 ケース, a JAN code).  |
| `in_stock` | boolean |  | true (the site default) lists in-stock items only; false also includes out-of-stock items.  |
| `condition` | string |  | Only new or only used items.  |
| `price_max` | number |  | Highest price in yen (tax included).  |
| `price_min` | number |  | Lowest price in yen (tax included).  |
| `free_shipping` | boolean |  | Only items with free shipping.  |

## Details

Keyword product search on Yahoo! Shopping Japan: one page of results (30 organic plus sponsored rows) with tax-included price, struck-through reference price and discount, effective price after points, stock and used/new labels, free-shipping flag, delivery estimate, store id/name/rating, review rating/count, brand, JAN and image; plus the site's hit total and the next page. Filters: price range, condition, in-stock only, free shipping, sort.

### When to use

To find products, compare prices or check availability on Yahoo! Shopping Japan; pass a row's store_id and item_code to item for variants and shipping fee.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/shopping-yahoo-co-jp/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ロードバイク"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `condition` | string | No | Only new or only used items. |
| `free_shipping` | boolean | No | Only items with free shipping. |
| `in_stock` | boolean | No | true (the site default) lists in-stock items only; false also includes out-of-stock items. |
| `page` | number | No | Result page; 30 organic results per page plus sponsored rows. Use next_page from the previous call. |
| `price_max` | number | No | Highest price in yen (tax included). |
| `price_min` | number | No | Lowest price in yen (tax included). |
| `query` | string | Yes | Keywords, Japanese or Latin (e.g. ロードバイク, iPhone 15 ケース, a JAN code). |
| `sort` | string | No | Sort. |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 44,
  "country": "JP",
  "currency": "JPY",
  "next_page": 2,
  "observed_at_ms": 1796569541557,
  "page": 1,
  "products": [
    {
      "brand": "EIZER",
      "condition": "new",
      "delivery_text": "最短12/8お届け",
      "discount_percent": 5,
      "effective_price": 41699,
      "free_shipping": true,
      "id": "isshoudou_schneizer-r101-2016",
      "image_url": "https://item-shopping.c.yimg.jp/i/j/isshoudou_schneizer-r101-2016?resolution=2x",
      "in_stock": true,
      "item_code": "schneizer-r101-2016",
      "jan_code": null,
      "name": "ロードバイク 700C 14段変速 軽量アルミ マットブラック 艶消し 自転車本体 通勤 通学 700x23C EIZER アイゼル R101",
      "original_price": 49800,
      "point_rate_percent": 13,
      "price": 47310,
      "review_count": 42,
      "review_rating": 4.17,
      "sponsored": true,
      "store": {
        "id": "isshoudou",
        "is_best_store": false,
        "name": "自転車の一勝堂",
        "rating": null,
        "rating_count": null
      },
      "store_id": "isshoudou",
      "url": "https://store.shopping.yahoo.co.jp/isshoudou/schneizer-r101-2016.html"
    }
  ],
  "query": "ロードバイク",
  "sort": "recommended",
  "total": 1550990,
  "total_pages": 50
}
```

### Notes

- Data comes from Yahoo! Shopping Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/shopping-yahoo-co-jp/search.json`](../../../catalog/models/shopping-yahoo-co-jp/search.json) · Store page: https://www.sandbase.ai/model/shopping-yahoo-co-jp/search
