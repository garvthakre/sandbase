# Amazon Japan Product API: pricing, parameters and code examples

`amazon-co-jp/product` · data API · Amazon Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-co-jp%2Fproduct#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get public Amazon.co.jp product details by ASIN or URL: title, brand, JPY price and list price for delivery to Tokyo 100-0001, stock text, buy-box seller and shipper ('Vendido por' / 'Enviado por'), rating summary,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-jp%2Fproduct#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-jp%2Fproduct#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-co-jp/product", "asin": "B0C93G2M83"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-co-jp/product', {'asin': 'B0C93G2M83'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-co-jp/product", {
  "asin": "B0C93G2M83"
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
	result, err := c.Run(ctx, "amazon-co-jp/product", sandbase.Params{
		"asin": "B0C93G2M83",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-co-jp/product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.co.jp product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.jp/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.co.jp ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |

## Details

The Amazon Japan Product API retrieves public product listing details from Amazon.co.jp, including pricing, availability, review scores, specifications, and media assets. Requests require either a 10-character Amazon Standard Identification Number (ASIN) or a valid product URL. Pricing and delivery availability reflect shipping to Tokyo postal code 100-0001.

### Use cases

- Tracking JPY price fluctuations and stock status for products sold on Amazon.co.jp.
- Extracting technical specifications and feature bullet points to populate catalog databases.
- Monitoring Buy Box seller assignments and Amazon fulfillment status.
- Retrieving full-resolution product images and thumbnail URLs for e-commerce research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-co-jp/product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B0C93G2M83"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.co.jp ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `url` | string | No | HTTPS amazon.co.jp product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.jp/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B0C93G2M83",
  "asin_redirected": false,
  "availability_text": "在庫あり。",
  "brand": "Amazonベーシック(Amazon Basics)",
  "byline": "Amazonベーシック(Amazon Basics)のストアを表示",
  "country": "JP",
  "features": [
    "USB-IF認証を取得済みで、あらゆるUSB-C対応デバイスに接続します。スマートフォン、パワーバンク、ウォール/カーチャージャー、ハードドライブ、タブレット、ノートパソコン(最大240W)などの間の電力転送/充電およびデータ転送用"
  ],
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": null,
    "currency": null,
    "display": null
  },
  "observed_at_ms": 1798477238973,
  "photos": [
    {
      "thumbnail_url": "https://m.media-amazon.com/images/I/31fczZ3RRnL._AC_US40_.jpg",
      "url": "https://m.media-amazon.com/images/I/61krG1Oz-LL._AC_SL1500_.jpg"
    }
  ],
  "price": {
    "amount": 1140,
    "currency": "JPY",
    "display": "¥1,140"
  },
  "requested_asin": "B0C93G2M83",
  "review_summary": {
    "count_text": "(2,223)",
    "rating": 4.4,
    "rating_count": 2223,
    "rating_text": "5つ星のうち4.4"
  },
  "savings_percent": null,
  "seller": "Amazon.co.jp",
  "seller_id": null,
  "ships_from": "Amazon.co.jp",
  "sold_by_amazon": true,
  "specifications": [
    {
      "name": "ブランド",
      "value": "Amazonベーシック(Amazon Basics)"
    }
  ],
  "title": "Amazonベーシック USB4ケーブル USB-C - USB-C 240W 40Gbps 1m Thunderbolt 3/4対応 8Kビデオ 急速充電ケーブル USB-IF認証取得",
  "url": "https://www.amazon.co.jp/dp/B0C93G2M83",
  "variations": {
    "dimensions": [],
    "variants": []
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The canonical 10-character alphanumeric product identifier on Amazon.co.jp. |
| `availability_text` | Raw stock and availability status message displayed on the product page in Japanese. |
| `price.amount` | Current selling price as an integer representing Japanese Yen (JPY). |
| `price.display` | Formatted current price string including the currency symbol (e.g., ¥1,140). |
| `seller` | Name of the merchant holding the Buy Box who sells the product. |
| `ships_from` | Entity responsible for packing and dispatching the product order. |
| `review_summary.rating` | Average product customer review score out of 5.0. |
| `review_summary.rating_count` | Total count of customer ratings submitted for the product. |
| `photos[].url` | Direct URL to the high-resolution version of the product image. |
| `specifications[].name` | Label for an item specification attribute, such as brand or connector type. |

### Notes

- Input must provide either a 10-character 'asin' string or an HTTPS Amazon Japan product 'url' using standard '/dp/{asin}' or '/gp/product/{asin}' path structures.
- Fields such as 'list_price.amount' or 'savings_percent' return null when the listing does not have an active manufacturer or reference list price.
- To find ASINs or discover products via text queries before retrieving full details, use the [amazon-co-jp/search](search.md) API.
- Data comes from Amazon Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-co-jp/product.json`](../../../catalog/models/amazon-co-jp/product.json) · Store page: https://www.sandbase.ai/model/amazon-co-jp/product
