# Mercari Japan Item Search API: pricing, parameters and code examples

`jp-mercari/search` · data API · Mercari Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercari-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jp-mercari%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery and price research on Mercari Japan, including sold listings for realised prices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jp-mercari%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jp-mercari%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jp-mercari/search", "keyword": "ロードバイク"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jp-mercari/search', {'keyword': 'ロードバイク'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jp-mercari/search", {
  "keyword": "ロードバイク"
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
	result, err := c.Run(ctx, "jp-mercari/search", sandbase.Params{
		"keyword": "ロードバイク",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jp-mercari/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | score (relevance), price or created_time (listing time).  |
| `order` | string |  | Sort direction.  |
| `status` | string |  | Restrict to one sale status. Omitted: the site's default (on sale and in-trade listings).  |
| `keyword` | string |  | Search words as typed into the site's search box (Japanese or English). At least one of keyword, category_id, brand_id or seller_id is required.  |
| `brand_id` | number |  | Mercari brand id (e.g. 15487 任天堂).  |
| `condition` | array |  | Item conditions to include: new 新品、未使用, like_new 未使用に近い, good 目立った傷や汚れなし, fair やや傷や汚れあり, poor 傷や汚れあり, bad 全体的に状態が悪い. Omitted: all.  |
| `page_size` | number |  | Rows per page; the site's own page is 120.  |
| `price_max` | number |  | Maximum price in yen (0 or omitted: no ceiling).  |
| `price_min` | number |  | Minimum price in yen.  |
| `seller_id` | string |  | Only this seller's listings (numeric user id). Pattern: ^[0-9]{1,12}$.  |
| `category_id` | number |  | Mercari category id (e.g. 7002 Nintendo Switch); ids come from search rows, `item` category_path and `suggest`.  |
| `continuation` | string |  | `continuation` from the previous page of the same search (v1:<page>).  |
| `exclude_keyword` | string |  | Words to exclude.  |

## Details

This API searches Mercari Japan consumer listings and Mercari Shops stores using keywords, categories, brands, or seller IDs. It returns matching listings with item IDs, titles, prices in JPY, item conditions, photo URLs, and timestamps. Requests require at least one filter among keyword, category_id, brand_id, or seller_id.

### Use cases

- Track market prices and historical sales volumes for specific second-hand products in Japan.
- Discover newly listed items in target categories using creation time sorting.
- Monitor active and sold listings for a specific seller ID.
- Filter product availability by condition and price ceilings to find bargain inventory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jp-mercari/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "ロードバイク"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand_id` | number | No | Mercari brand id (e.g. 15487 任天堂). |
| `category_id` | number | No | Mercari category id (e.g. 7002 Nintendo Switch); ids come from search rows, `item` category_path and `suggest`. |
| `condition` | array<string> | No | Item conditions to include: new 新品、未使用, like_new 未使用に近い, good 目立った傷や汚れなし, fair やや傷や汚れあり, poor 傷や汚れあり, bad 全体的に状態が悪い. Omitted: all. |
| `continuation` | string | No | `continuation` from the previous page of the same search (v1:<page>). |
| `exclude_keyword` | string | No | Words to exclude. |
| `keyword` | string | No | Search words as typed into the site's search box (Japanese or English). At least one of keyword, category_id, brand_id or seller_id is required. |
| `order` | string | No | Sort direction. |
| `page_size` | number | No | Rows per page; the site's own page is 120. |
| `price_max` | number | No | Maximum price in yen (0 or omitted: no ceiling). |
| `price_min` | number | No | Minimum price in yen. |
| `seller_id` | string | No | Only this seller's listings (numeric user id). Pattern: ^[0-9]{1,12}$. |
| `sort` | string | No | score (relevance), price or created_time (listing time). |
| `status` | string | No | Restrict to one sale status. Omitted: the site's default (on sale and in-trade listings). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "v1:1",
  "count": 120,
  "country": "JP",
  "currency": "JPY",
  "filters": {
    "brand_id": null,
    "category_id": null,
    "condition": [],
    "exclude_keyword": null,
    "order": "desc",
    "price_max": null,
    "price_min": null,
    "seller_id": null,
    "sort": "score",
    "status": null
  },
  "items": [
    {
      "auction": null,
      "brand": {
        "id": "3381",
        "name": "GT"
      },
      "category_id": 9644,
      "condition": {
        "code": "bad",
        "id": 6
      },
      "created_at": "2026-12-28T12:52:29Z",
      "is_no_price": false,
      "item_id": "m66897530380",
      "marketplace": "mercari",
      "photos": [
        "https://static.mercdn.net/item/detail/webp/photos/m66897530380_1.jpg?1798462349"
      ],
      "price": 8000,
      "seller_id": "751478475",
      "shipping_payer": "buyer",
      "shop_id": null,
      "status": "on_sale",
      "thumbnails": [
        "https://static.mercdn.net/thumb/item/webp/m66897530380_1.jpg?1798462349"
      ],
      "title": "【引き取り限定】GTロードバイク　GTR シリーズ4 ／ XSサイズ",
      "updated_at": "2026-12-28T15:51:58Z",
      "url": "https://jp.mercari.com/item/m66897530380"
    }
  ],
  "keyword": "ロードバイク",
  "observed_at_ms": 1798476430922,
  "total_capped": true,
  "total_found": 15000
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].item_id` | Unique Mercari item identifier, prefixed with 'm' for individual listings. |
| `items[].title` | Product title as listed by the seller on Mercari Japan. |
| `items[].price` | Listing price expressed as an integer in Japanese Yen (JPY). |
| `items[].status` | Current transaction state of the listing, such as 'on_sale' or sold. |
| `items[].condition.code` | Item wear classification, ranging from 'new' to 'bad'. |
| `items[].shipping_payer` | Indicates whether the buyer or the seller pays for shipping. |
| `items[].created_at` | Timestamp when the listing was published, in ISO 8601 UTC format. |
| `items[].photos[]` | Full-size image URLs for the listing hosted on Mercari's CDN. |
| `continuation` | Pagination token to provide in the next request's continuation parameter to retrieve the next page. |
| `total_found` | Total estimated count of matching listings found for the query. |

### Notes

- At least one of keyword, category_id, brand_id, or seller_id must be provided in the request.
- Pagination is handled via the continuation token returned in the response rather than standard offset numbers.
- Category IDs can be discovered using [jp-mercari/suggest](suggest.md), and full listing details can be retrieved with [jp-mercari/item](item.md).
- Data comes from Mercari Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jp-mercari/search.json`](../../../catalog/models/jp-mercari/search.json) · Store page: https://www.sandbase.ai/model/jp-mercari/search
