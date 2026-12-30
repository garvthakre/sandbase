# Mercari Japan Item API: pricing, parameters and code examples

`jp-mercari/item` · data API · Mercari Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercari-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jp-mercari%2Fitem#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A pasted jp.mercari.com item or Mercari Shops product URL, or an item id, when price, condition, sold state, seller or photos are needed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jp-mercari%2Fitem#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jp-mercari%2Fitem#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jp-mercari/item", "item_id": "m99246164444"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jp-mercari/item', {'item_id': 'm99246164444'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jp-mercari/item", {
  "item_id": "m99246164444"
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
	result, err := c.Run(ctx, "jp-mercari/item", sandbase.Params{
		"item_id": "m99246164444",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jp-mercari/item` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Listing URL: https://jp.mercari.com/item/m{digits} or https://jp.mercari.com/shops/product/{id}. Provide either url or item_id.  |
| `item_id` | string |  | Marketplace item id (m58700833008) or Mercari Shops product id (2JaYJXjzvBWp9fgnyqx4xz). Pattern: ^(m[0-9]{8,14}\|[A-Za-z0-9]{22})$.  |
| `language` | string |  | Language of the site's own labels (condition, category, shipping). Seller-written title and description stay as written.  |

## Details

This API retrieves details for a single Mercari Japan marketplace listing or Mercari Shops product. It returns listing metadata such as title, price in JPY, status, condition, photos, seller profile, and shipping terms. Requests require either a listing URL or an item ID.

### Use cases

- Monitor item price changes and availability status across Mercari Japan listings.
- Verify item condition, brand, and category hierarchy when analyzing second-hand product listings.
- Extract high-resolution product image URLs and full seller descriptions for external cataloging.
- Assess seller reliability using review ratings, star ratings, and historical sales counts before purchasing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jp-mercari/item" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_id": "m99246164444"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | string | No | Marketplace item id (m58700833008) or Mercari Shops product id (2JaYJXjzvBWp9fgnyqx4xz). Pattern: ^(m[0-9]{8,14}/[A-Za-z0-9]{22})$. |
| `language` | string | No | Language of the site's own labels (condition, category, shipping). Seller-written title and description stay as written. |
| `url` | string | No | Listing URL: https://jp.mercari.com/item/m{digits} or https://jp.mercari.com/shops/product/{id}. Provide either url or item_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": {
    "id": "1892",
    "name": "無印良品"
  },
  "category_path": [
    {
      "id": 3088,
      "name": "ファッション"
    }
  ],
  "comment_count": 2,
  "condition": {
    "description": "細かな使用感・傷・汚れはあるが、目立たない",
    "id": 3,
    "name": "目立った傷や汚れなし"
  },
  "country": "JP",
  "created_at": "2026-12-21T06:06:24Z",
  "currency": "JPY",
  "description": "ご覧いただきありがとうございます！\n\n無印良品\n撥水　リップストップ　リュックサック\n黒・タテ４８×ヨコ２７×マチ１８ｃｍ\n\nカラー・ブラック\n定価・4990円\n\n使用しないため出品します。数回使用しています。ご理解いただける方のみご購入お願いします。",
  "item_id": "m99246164444",
  "like_count": 13,
  "marketplace": "mercari",
  "observed_at_ms": 1798476429426,
  "photos": [
    "https://static.mercdn.net/item/detail/orig/photos/m99246164444_1.jpg?1797833184"
  ],
  "price": 4100,
  "seller": {
    "id": "869812187",
    "listings_count": 61,
    "name": "sora",
    "quick_shipper": false,
    "rating_count": 92,
    "ratings": {
      "bad": 0,
      "good": 92,
      "normal": 0
    },
    "star_rating": 5,
    "type": "individual",
    "url": "https://jp.mercari.com/user/profile/869812187"
  },
  "shipping": {
    "days_to_ship": {
      "label": "4~7日で発送",
      "max": 7,
      "min": 4
    },
    "from_prefecture": "兵庫県",
    "method": "ゆうゆうメルカリ便",
    "payer": "seller",
    "payer_label": "送料込み(出品者負担)"
  },
  "size": null,
  "status": "on_sale",
  "title": "無印良品　撥水リップストップ リュックサック　MUJI リュック　デイバッグ",
  "updated_at": "2026-12-27T15:27:51Z",
  "url": "https://jp.mercari.com/item/m99246164444",
  "variants": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_id` | Unique alphanumeric identifier for the Mercari item or Mercari Shops product. |
| `price` | Listing price expressed as an integer in JPY. |
| `status` | Current sales state of the item, such as on_sale, trading, sold_out, stopped, or cancelled. |
| `condition.name` | Item condition classification in the selected response language. |
| `category_path[]` | Ordered list of category objects defining the product hierarchy from top level to specific category. |
| `photos[]` | Array of full-resolution image URLs uploaded by the seller for the listing. |
| `seller.id` | Unique user or shop identifier for the account selling the item. |
| `seller.ratings.good` | Total count of positive reviews received by the seller. |
| `shipping.payer` | Party responsible for shipping costs, typically seller or buyer. |
| `shipping.days_to_ship.max` | Maximum estimated business days before the seller dispatches the item. |

### Notes

- Provide either url (e.g., https://jp.mercari.com/item/m... or /shops/product/...) or item_id; supplying both is not necessary.
- Item IDs must match standard marketplace formats (starting with 'm' followed by 8 to 14 digits) or 22-character Shops product IDs.
- Deleted or non-existent listing IDs return a status of not_found.
- To discover item IDs across broader queries or track a merchant's inventory, use [jp-mercari/search](search.md) or [jp-mercari/seller-items](seller-items.md).
- Data comes from Mercari Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jp-mercari/item.json`](../../../catalog/models/jp-mercari/item.json) · Store page: https://www.sandbase.ai/model/jp-mercari/item
