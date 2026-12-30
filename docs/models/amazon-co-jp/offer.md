# Amazon Japan Offer API: pricing, parameters and code examples

`amazon-co-jp/offer` · data API · Amazon Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-co-jp%2Foffer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the featured buy-box offer for one Amazon.co.jp ASIN or product URL: JPY price, list price and discount, stock state and text, seller and shipper, delivery promise to Tokyo 100-0001 and the other-offers summary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-jp%2Foffer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-co-jp%2Foffer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-co-jp/offer", "asin": "B0C93G2M83"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-co-jp/offer', {'asin': 'B0C93G2M83'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-co-jp/offer", {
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
	result, err := c.Run(ctx, "amazon-co-jp/offer", sandbase.Params{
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

Same call via the path form: `POST /v1/api/amazon-co-jp/offer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | HTTPS amazon.co.jp product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.jp/(?:[^?#]*/)?(?:dp\|gp/product)/[A-Za-z0-9]{10}(?:[/?#]\|$).  |
| `asin` | string |  | Amazon.co.jp ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$.  |
| `include_other_offers` | boolean |  | Also fetch the first page (up to 10) of other sellers' offers. One extra request.  |

## Details

The Amazon Japan Offer API returns current featured buy-box offer details for an Amazon.co.jp product, including price, stock status, seller identity, and delivery estimates for Tokyo (postal code 100-0001). Requests require either a 10-character ASIN or a direct Amazon.co.jp product URL, with an optional flag to fetch additional marketplace offers.

### Use cases

- Track price fluctuations and discount changes on Amazon.co.jp buy-box offers.
- Verify product stock availability and delivery estimates for orders shipping within Tokyo.
- Audit whether an item is currently sold or fulfilled directly by Amazon versus third-party sellers.
- Monitor competitor pricing and fulfillment methods by inspecting secondary marketplace offers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-co-jp/offer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"asin": "B0C93G2M83"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asin` | string | No | Amazon.co.jp ASIN, or ISBN-10 for books. Pattern: ^[A-Za-z0-9]{10}$. |
| `include_other_offers` | boolean | No | Also fetch the first page (up to 10) of other sellers' offers. One extra request. |
| `url` | string | No | HTTPS amazon.co.jp product URL (/dp/{asin} or /gp/product/{asin}). Pattern: ^https://(?:www\.)?amazon\.co\.jp/(?:[^?#]*/)?(?:dp/gp/product)/[A-Za-z0-9]{10}(?:[/?#]/$). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "asin": "B0C93G2M83",
  "asin_redirected": false,
  "availability_text": "在庫あり。",
  "country": "JP",
  "delivery_date_text": "12月31日 木曜日にお届け",
  "delivery_price_text": "無料",
  "delivery_text": "無料配送 12月31日 木曜日 にお届け（初回注文特典） 詳細を見る",
  "fulfilled_by_amazon": true,
  "in_stock": true,
  "list_price": {
    "amount": null,
    "currency": null,
    "display": null
  },
  "observed_at_ms": 1798477239062,
  "offer_state": "featured_offer",
  "other_offers": null,
  "other_offers_text": null,
  "price": {
    "amount": 1140,
    "currency": "JPY",
    "display": "¥1,140"
  },
  "requested_asin": "B0C93G2M83",
  "savings_percent": null,
  "secondary_delivery_text": "または 最も早い配送 本日中 にお届け（ 2 時間 24 分 以内にご注文の場合） 詳細を見る",
  "seller": "Amazon.co.jp",
  "seller_id": null,
  "ships_from": "Amazon.co.jp",
  "sold_by_amazon": true,
  "title": "Amazonベーシック USB4ケーブル USB-C - USB-C 240W 40Gbps 1m Thunderbolt 3/4対応 8Kビデオ 急速充電ケーブル USB-IF認証取得",
  "url": "https://www.amazon.co.jp/dp/B0C93G2M83"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `asin` | The resolved 10-character Amazon Standard Identification Number for the product. |
| `in_stock` | A boolean indicating whether the item is currently available for purchase. |
| `availability_text` | The raw stock status string displayed on the product listing, such as '在庫あり。'. |
| `price.amount` | The current numeric purchase price in Japanese Yen (JPY). |
| `price.currency` | The three-letter currency code for the price, which is JPY. |
| `seller` | The display name of the merchant selling the product, such as Amazon.co.jp or a third-party seller. |
| `ships_from` | The entity or fulfillment provider responsible for shipping the order. |
| `fulfilled_by_amazon` | A boolean indicating whether the product is fulfilled by Amazon logistics. |
| `delivery_date_text` | The localized estimated delivery date text for destinations in Tokyo postal code 100-0001. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the offer data was observed. |

### Notes

- Provide either an `asin` (10-character string or ISBN-10) or a full Amazon.co.jp product `url` starting with `https://www.amazon.co.jp/dp/` or `/gp/product/`.
- Setting `include_other_offers` to true retrieves up to 10 additional seller listings from the first page of the public all-offers panel.
- Fields such as `list_price`, `savings_percent`, and `other_offers` can return `null` if no list price or secondary sellers are published.
- For broader catalog attributes like full descriptions and dimensions, use the [amazon-co-jp/product](product.md) API.
- Data comes from Amazon Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-co-jp/offer.json`](../../../catalog/models/amazon-co-jp/offer.json) · Store page: https://www.sandbase.ai/model/amazon-co-jp/offer
