# Amazon Japan Product Search API: pricing, parameters and code examples

`amazon-co-jp/search` · data API · Amazon Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-co-jp%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Amazon.co.jp by keyword and return one result page: ASIN, title, JPY price and list price for delivery to Tokyo 100-0001, rating and rating count, Prime badge, sponsored flag and product URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-jp%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-jp%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-co-jp/search", "query": "usb c cable"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-co-jp/search', {'query': 'usb c cable'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-co-jp/search", {
  "query": "usb c cable"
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
	result, err := c.Run(ctx, "amazon-co-jp/search", sandbase.Params{
		"query": "usb c cable",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-co-jp/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Search keywords, as typed in the Amazon.co.jp search box.  |

## Details

This API queries Amazon.co.jp search results using keywords and returns one page of matching products. Each result includes the ASIN, title, JPY price and list price calculated for delivery to Tokyo (100-0001), ratings, review counts, Prime eligibility, and sponsored status. It requires a query string and optionally accepts a page number.

### Use cases

- Track search ranking positions and sponsored placement for specific keywords on Amazon Japan.
- Monitor competitive pricing and discount rates against list prices in JPY.
- Harvest product ASINs matching targeted search phrases to feed into detailed catalog scrapers.
- Audit product rating averages and total review counts across top search results.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-co-jp/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "usb c cable"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `query` | string | Yes | Search keywords, as typed in the Amazon.co.jp search box. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 53,
  "country": "JP",
  "has_more": true,
  "next_page": 2,
  "observed_at_ms": 1798473986678,
  "page": 1,
  "query": "usb c cable",
  "results": [
    {
      "asin": "B0F1FB6KNX",
      "badge": null,
      "delivery_text": "無料配送 12月31日 木曜日 にお届け 初回のご注文の場合",
      "image_url": "https://m.media-amazon.com/images/I/61fAVAKgRnL._AC_UL320_.jpg",
      "list_price": {
        "amount": 899,
        "currency": "JPY",
        "display": "¥899"
      },
      "price": {
        "amount": 799,
        "currency": "JPY",
        "display": "¥799"
      },
      "prime": false,
      "rating": 4,
      "rating_count": 3275,
      "sponsored": true,
      "title": "USB Cケーブル【1M 2本セット】 USB A to USB-C 3A急速充電 タイプc ケーブル 高耐久 PD対応 断線防止 データ転送 Type-c コード for iPhone 17/16/15 Pro/Pro Max、for MacBook Pro/Air/IPad Pro 12.9/11/Air 5...",
      "url": "https://www.amazon.co.jp/dp/B0F1FB6KNX"
    }
  ],
  "url": "https://www.amazon.co.jp/s?k=usb+c+cable&ref=nb_sb_noss"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].asin` | The 10-character Amazon Standard Identification Number identifying the product. |
| `results[].title` | The complete title of the product as displayed in search results. |
| `results[].price.amount` | The current selling price of the item as an integer in Japanese Yen (JPY). |
| `results[].list_price.amount` | The reference or original list price in JPY, or null if no discount is listed. |
| `results[].rating` | The product's average customer review rating on a 5-point scale. |
| `results[].rating_count` | The total number of customer reviews and ratings submitted for the item. |
| `results[].sponsored` | Boolean flag indicating whether the listing is an advertisement placed in search results. |
| `results[].delivery_text` | Localized Japanese delivery estimate string for shipping to Tokyo postal code 100-0001. |
| `has_more` | Boolean indicating whether additional result pages are available beyond the current response. |
| `next_page` | The page number to pass in subsequent requests to fetch the next set of items. |

### Notes

- Pagination is supported from page 1 up to page 20 using the `page` parameter.
- Delivery estimates and pricing are calculated specifically based on delivery to Tokyo postal code 100-0001.
- To retrieve full specifications, descriptions, and stock status for an ASIN returned in search, use [amazon-co-jp/product](product.md).
- To retrieve keyword autocomplete ideas before executing a search, use [amazon-co-jp/suggestions](suggestions.md).
- Data comes from Amazon Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-co-jp/search.json`](../../../catalog/models/amazon-co-jp/search.json) · Store page: https://www.sandbase.ai/model/amazon-co-jp/search
