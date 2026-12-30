# Mercari Japan Seller Items API: pricing, parameters and code examples

`jp-mercari/seller-items` · data API · Mercari Japan · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercari-japan.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jp-mercari%2Fseller-items#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What one seller offers now or has sold.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jp-mercari%2Fseller-items#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jp-mercari%2Fseller-items#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jp-mercari/seller-items", "user_id": "869812187"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jp-mercari/seller-items', {'user_id': '869812187'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jp-mercari/seller-items", {
  "user_id": "869812187"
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
	result, err := c.Run(ctx, "jp-mercari/seller-items", sandbase.Params{
		"user_id": "869812187",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jp-mercari/seller-items` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page.  |
| `status` | string |  | Sale status to list.  |
| `user_id` | string | yes | Numeric user id (869812187) or a https://jp.mercari.com/user/profile/{id} URL.  |
| `continuation` | string |  | `continuation` from the previous page of the same seller and status.  |

## Details

This API retrieves a list of product listings for a specified Mercari Japan seller, ordered from newest to oldest within a chosen sale status. It requires a seller identifier or profile URL and can be filtered by sale status (`on_sale`, `sold_out`, or `trading`). Each listing record includes details such as price in JPY, category path, brand, shipping prefecture, and thumbnail URLs.

### Use cases

- Monitor newly posted inventory from specific high-volume or specialty sellers.
- Track historical sales and realized prices of a merchant by querying the sold-out status.
- Sync an individual seller's current catalog into an external proxy-buying or inventory tool.
- Analyze shipping locations and category specializations for target seller profiles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jp-mercari/seller-items" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"user_id": "869812187"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | `continuation` from the previous page of the same seller and status. |
| `limit` | number | No | Rows per page. |
| `status` | string | No | Sale status to list. |
| `user_id` | string | Yes | Numeric user id (869812187) or a https://jp.mercari.com/user/profile/{id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": null,
  "count": 7,
  "country": "JP",
  "currency": "JPY",
  "items": [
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
      "comment_count": 0,
      "created_at": "2026-12-21T06:06:24Z",
      "from_prefecture": "兵庫県",
      "is_no_price": false,
      "item_id": "m99246164444",
      "like_count": 0,
      "price": 4100,
      "status": "on_sale",
      "thumbnails": [
        "https://static.mercdn.net/thumb/item/jpeg/m99246164444_1.jpg?1797833184"
      ],
      "title": "無印良品　撥水リップストップ リュックサック　MUJI リュック　デイバッグ",
      "updated_at": "2026-12-27T15:27:51Z",
      "url": "https://jp.mercari.com/item/m99246164444"
    }
  ],
  "observed_at_ms": 1798473011714,
  "status": "on_sale",
  "user_id": "869812187"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | Cursor token to pass in the next request to fetch the next page of results, or null when no more pages exist. |
| `count` | Number of items returned in the current page. |
| `items[].item_id` | Unique alphanumeric identifier for the Mercari item. |
| `items[].title` | Title of the listing in Japanese text. |
| `items[].price` | Listing price expressed as an integer in Japanese Yen (JPY). |
| `items[].status` | Sales status of the item, such as on_sale, trading, or sold_out. |
| `items[].category_path[].name` | Name of each level in the hierarchical category classification. |
| `items[].from_prefecture` | Japanese prefecture from which the seller ships the item. |
| `items[].created_at` | ISO 8601 UTC timestamp indicating when the listing was created. |

### Notes

- The `user_id` parameter accepts either a bare numeric account ID (e.g., `869812187`) or a full profile URL (`https://jp.mercari.com/user/profile/{id}`).
- Pagination is cursor-based; pass the string from `continuation` into subsequent requests until it returns null.
- To filter an individual seller's listings by keywords, item conditions, or price limits, use [jp-mercari/search](search.md) with the `seller_id` parameter.
- Data comes from Mercari Japan and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jp-mercari/seller-items.json`](../../../catalog/models/jp-mercari/seller-items.json) · Store page: https://www.sandbase.ai/model/jp-mercari/seller-items
