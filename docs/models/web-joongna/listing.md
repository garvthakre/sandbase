# Joongna Listing API: pricing, parameters and code examples

`web-joongna/listing` · data API · Joongna · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/joongna.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-joongna%2Flisting#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking whether one listing is still for sale, and its condition, configuration, shipping and photos.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-joongna%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-joongna%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-joongna/listing", "listing_id": 219895209}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-joongna/listing', {'listing_id': 219895209})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-joongna/listing", {
  "listing_id": 219895209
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
	result, err := c.Run(ctx, "web-joongna/listing", sandbase.Params{
		"listing_id": 219895209,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/web-joongna/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | The listing's address, e.g. https://web.joongna.com/product/235012655.  |
| `listing_id` | number |  | listing_id from search, e.g. 235012655. Give this or url.  |

## Details

This API retrieves detailed data for an individual Joongna marketplace listing, including its current status, price in KRW, condition, shipping terms, and photo URLs. It requires either a numeric listing ID or the product page URL. If an item has been deleted or hidden by the seller, it returns as not found.

### Use cases

- Check whether a specific secondhand listing is still active or already sold.
- Retrieve supported delivery options and shipping fees for an item.
- Extract item condition, seller descriptions, and high-resolution photo URLs for cataloging.
- Verify the listed asking price in South Korean Won (KRW) against market trends.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-joongna/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": 219895209}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | number | No | listing_id from search, e.g. 235012655. Give this or url. |
| `url` | string | No | The listing's address, e.g. https://web.joongna.com/product/235012655. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "accessories": null,
  "bumped_at": "2026-09-09T20:58:22+09:00",
  "category": [
    {
      "id": 11,
      "name": "리빙/생활"
    }
  ],
  "condition": "new",
  "contacts_masked": false,
  "currency": "KRW",
  "description": "아이폰15 바나나 젤리 케이스 운미포 3000원에 판매합니다.\n새상품입니다.\n\n※ 에눌, 교환, 환불 불가 (차단하겠습니다) ※\n※ 배송재촉하지 말아주세요 (보통은 주말이 아닐경우 입금 다음날에 보내드리고, 정 부득이한 사정이 있을시에는 늦어도 입금 +3일까지는 배송부칩니다. 늦어...",
  "detected": null,
  "image_urls": [
    "https://img2.joongna.com/cafe-article-data/live/2025/09/21/1117657127/1758428152459_000_AyRQu_main.jpg?impolicy=resize&format=webp"
  ],
  "in_person": false,
  "labels": [
    "택배거래"
  ],
  "listing_id": 219895209,
  "model": null,
  "observed_at_ms": 1798476525853,
  "price_krw": 3000,
  "quantity": 1,
  "self_inspection": null,
  "shipping": {
    "available": true,
    "fees": [
      {
        "method": "standard",
        "price_krw": 4000
      }
    ],
    "included_in_price": false,
    "notes": []
  },
  "status": "on_sale",
  "title": "(새상품) 아이폰15 바나나 과일 젤리 케이스 폰케이스",
  "trade_places": [],
  "updated_at": "2026-09-09T20:58:22+09:00",
  "url": "https://web.joongna.com/product/219895209",
  "view_count": 95
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status` | Current listing availability state, such as on_sale. |
| `price_krw` | Asking price of the item in South Korean Won (KRW). |
| `condition` | Item condition declared by the seller, such as new. |
| `category[].name` | Name of the hierarchical category assigned to the listing. |
| `shipping.available` | Boolean flag indicating whether shipping delivery is offered. |
| `shipping.fees[].price_krw` | Delivery cost in South Korean Won (KRW) for a specific shipping method. |
| `image_urls[]` | Direct URL string pointing to an uploaded listing image. |
| `bumped_at` | ISO 8601 timestamp with timezone offset indicating when the listing was last refreshed or bumped. |

### Notes

- Requests require either listing_id as a number or url as a string.
- Joongna does not provide an original listing creation timestamp or a date of sale.
- Removed or hidden items return a not_found response.
- To find listing IDs across marketplace items, use [web-joongna/search](search.md).
- Data comes from Joongna and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-joongna/listing.json`](../../../catalog/models/web-joongna/listing.json) · Store page: https://www.sandbase.ai/model/web-joongna/listing
