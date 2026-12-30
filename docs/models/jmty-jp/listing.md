# Jmty Listing API: pricing, parameters and code examples

`jmty-jp/listing` · data API · Jmty · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jmty.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jmty-jp%2Flisting#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search, or for a pasted jmty.jp listing URL (…/article-{id}); not_found when the listing was removed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jmty-jp%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jmty-jp%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jmty-jp/listing", "id": "1u7f6k"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jmty-jp/listing', {'id': '1u7f6k'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jmty-jp/listing", {
  "id": "1u7f6k"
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
	result, err := c.Run(ctx, "jmty-jp/listing", sandbase.Params{
		"id": "1u7f6k",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jmty-jp/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Listing id, the part after article- (e.g. 1tq59w). Pattern: ^[0-9a-z]{3,12}$.  |
| `url` | string |  | Listing URL like https://jmty.jp/okinawa/sale-ele/article-1tq59w (the /s/ smartphone form also works).  |

## Details

This API retrieves detailed metadata for a single Jmty (jmty.jp) classified listing. It returns product information, pricing, descriptions, categories, geographic coordinates, handover options, poster reputation metrics, and image URLs. Requests require either a listing ID or a full Jmty listing URL.

### Use cases

- Retrieve complete descriptions and high-resolution photo URLs for listings discovered via search.
- Verify seller identity status and review counts before initiating a transaction.
- Extract latitude, longitude, and nearby train station names to calculate local travel distance.
- Track the listing status field to determine when an item has closed or sold.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jmty-jp/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "1u7f6k"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Listing id, the part after article- (e.g. 1tq59w). Pattern: ^[0-9a-z]{3,12}$. |
| `url` | string | No | Listing URL like https://jmty.jp/okinawa/sale-ele/article-1tq59w (the /s/ smartphone form also works). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "bic",
  "category_group": "sale",
  "category_group_name": "売ります・あげます",
  "category_name": "自転車",
  "city": "春日部市",
  "closed_message": null,
  "comments": 0,
  "country": "JP",
  "created_at": "2026-12-29T00:49:10.021+09:00",
  "currency": "JPY",
  "description": "折りたたみ自転車\nパールホワイト\n20インチ\n高炭素鋼フレーム\nカギ付き\n\n新品です。\n組立だけしました。\n室内保管してます。\n\nAmazonだと13980円です。",
  "favorites": 0,
  "genre": "折りたたみ自転車",
  "handover": {
    "delivery_by_seller": false,
    "locker": false,
    "pickup_by_buyer": true,
    "seller_delivery_cities": [],
    "seller_delivery_fee": null,
    "ships_nationwide": false
  },
  "id": "1u7f6k",
  "images": [
    "https://cdn.jmty.jp/articles/images/6b3284e23c3b32042599647f/slide_1798472930479.jpg"
  ],
  "inquiries": 0,
  "is_business": true,
  "is_free": false,
  "locations": [
    {
      "area_name": "埼玉県春日部市大衾",
      "block": null,
      "city": "春日部市",
      "latitude": 35.980441,
      "line": "東武野田線(東武アーバンパークライン（東武野田線）)",
      "longitude": 139.807988,
      "note": null,
      "prefecture": "saitama",
      "prefecture_name": "埼玉県",
      "station": "南桜井",
      "town": "大衾"
    }
  ],
  "observed_at_ms": 1798476572660,
  "online_purchasable": false,
  "payment_methods": [],
  "poster": {
    "bad_reviews": 1,
    "good_reviews": 133,
    "id": "582ed7b84d1aa10ec6e7b395",
    "identity_verified": true,
    "is_business": true,
    "listings_count": 25,
    "name": "ぷっちょ",
    "normal_reviews": 1,
    "profile_image_url": "https://cdn.jmty.jp/users/images/582ed7b84d1aa10ec6e7b395/icon_IMG_8652.JPG",
    "profile_url": "https://jmty.jp/profiles/582ed7b84d1aa10ec6e7b395",
    "rating": 5
  },
  "prefecture": "saitama",
  "price": 10000,
  "price_label": "10,000円",
  "status": "open",
  "subgenre": null,
  "title": "【売】折りたたみ自転車20インチ",
  "updated_at": "2026-12-29T00:49:13.805+09:00",
  "url": "https://jmty.jp/saitama/sale-bic/article-1u7f6k"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The alphanumeric listing identifier extracted from the URL. |
| `price` | Listing price as an integer in Japanese Yen (JPY). |
| `status` | Current listing availability state, such as 'open'. |
| `handover.pickup_by_buyer` | Boolean flag indicating whether in-person collection by the buyer is supported. |
| `locations[].station` | Name of the nearest train or subway station for the pickup area. |
| `locations[].latitude` | Latitude coordinate of the item's general location in decimal degrees. |
| `poster.rating` | Overall review rating score for the seller on a 1 to 5 scale. |
| `poster.identity_verified` | Boolean indicating whether the seller has verified their identity with Jmty. |
| `images[]` | Direct URL to an uploaded item photograph hosted on Jmty's CDN. |
| `created_at` | Publication timestamp in ISO 8601 format including timezone offset. |

### Notes

- Requests accept either an `id` (matching `^[0-9a-z]{3,12}$`) or a `url` (supporting both desktop and mobile `/s/` formats).
- Listings that have been removed or deleted will return a not_found error.
- To find listing IDs or URLs across categories and regions, query [jmty-jp/search](search.md).
- Data comes from Jmty and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jmty-jp/listing.json`](../../../catalog/models/jmty-jp/listing.json) · Store page: https://www.sandbase.ai/model/jmty-jp/listing
