# Joongna Used Goods Search API: pricing, parameters and code examples

`web-joongna/search` · data API · Joongna · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/joongna.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=web-joongna%2Fsearch#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding used goods for sale in Korea, or asking prices of a model including listings marked sold.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=web-joongna%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=web-joongna%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "web-joongna/search", "query": "아이폰 15 프로"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('web-joongna/search', {'query': '아이폰 15 프로'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("web-joongna/search", {
  "query": "아이폰 15 프로"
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
	result, err := c.Run(ctx, "web-joongna/search", sandbase.Params{
		"query": "아이폰 15 프로",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/web-joongna/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page, from 1.  |
| `sort` | string |  | relevance (default), newest by bumped_at, price_low or price_high.  |
| `query` | string |  | Words to look for, best in Korean, e.g. 아이폰 15 프로. Joongna matches loosely, so check titles. No slash. At least one of query and category_id is needed.  |
| `trade` | string |  | Keep only listings offered in person (in_person) or by parcel (parcel). Leave out for both.  |
| `max_price` | number |  | KRW, inclusive.  |
| `min_price` | number |  | KRW, inclusive.  |
| `category_id` | number |  | Joongna's category number, e.g. 6 phones and tablets, 1151 Apple phones. The categories function lists them.  |
| `region_code` | string |  | Korean administrative code of 2, 5 or 10 digits, e.g. 11 Seoul, 26 Busan, 41 Gyeonggi, 11680 Gangnam-gu. Needs trade in_person. Pattern: ^[0-9]{2}([0-9]{3}([0-9]{5})?)?$.  |
| `include_sold` | boolean |  | true also returns reserved and sold listings; see status on each. Joongna has no sold-only search, and with relevance or newest the first pages hold few or none: sort by price with a price range, or read later pages.…  |
| `certified_seller` | boolean |  | true keeps only sellers Joongna has certified (인증셀러).  |
| `shipping_included` | boolean |  | true keeps only listings whose price includes shipping.  |

## Details

This API searches secondhand marketplace listings on Joongna and returns 50 items per page with asking price, title, primary image, and trade location. Requests require at least a keyword query or a category ID, with optional filters for price ranges, transaction methods, regions, and seller certification. By default, results include only active listings unless specified otherwise.

### Use cases

- Tracking current asking prices for specific secondhand goods in South Korea.
- Monitoring newly posted listings for rare collectibles or consumer electronics.
- Finding nearby in-person trade opportunities within specific Korean administrative districts.
- Auditing past asking prices across active, reserved, and sold listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/web-joongna/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "아이폰 15 프로"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | number | No | Joongna's category number, e.g. 6 phones and tablets, 1151 Apple phones. The categories function lists them. |
| `certified_seller` | boolean | No | true keeps only sellers Joongna has certified (인증셀러). |
| `include_sold` | boolean | No | true also returns reserved and sold listings; see status on each. Joongna has no sold-only search, and with relevance or newest the first pages hold few or none: sort by price with a price range, or read later pages. Default false. |
| `max_price` | number | No | KRW, inclusive. |
| `min_price` | number | No | KRW, inclusive. |
| `page` | number | No | Page, from 1. |
| `query` | string | No | Words to look for, best in Korean, e.g. 아이폰 15 프로. Joongna matches loosely, so check titles. No slash. At least one of query and category_id is needed. |
| `region_code` | string | No | Korean administrative code of 2, 5 or 10 digits, e.g. 11 Seoul, 26 Busan, 41 Gyeonggi, 11680 Gangnam-gu. Needs trade in_person. Pattern: ^[0-9]{2}([0-9]{3}([0-9]{5})?)?$. |
| `shipping_included` | boolean | No | true keeps only listings whose price includes shipping. |
| `sort` | string | No | relevance (default), newest by bumped_at, price_low or price_high. |
| `trade` | string | No | Keep only listings offered in person (in_person) or by parcel (parcel). Leave out for both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "currency": "KRW",
  "next_page": 2,
  "observed_at_ms": 1798476532295,
  "page": 1,
  "results": [
    {
      "bumped_at": "2026-12-29T01:30:24+09:00",
      "contacts_masked": false,
      "image_url": "https://img2.joongna.com/media/original/2026/12/01/1796130576130Btu_oAvne.jpg?impolicy=thumb&size=150",
      "listing_id": 233402112,
      "price_krw": 5000,
      "shipping_included": true,
      "status": "on_sale",
      "title": "아이폰15프로맥스 맥세이프 케이스 팝니다(임팩트)",
      "trade_places": [],
      "url": "https://web.joongna.com/product/233402112"
    }
  ],
  "total_count": 1393
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].listing_id` | Unique integer identifier for the Joongna listing. |
| `results[].title` | Text title of the listing provided by the seller. |
| `results[].price_krw` | Asking price formatted as an integer in South Korean Won (KRW). |
| `results[].status` | Current availability state of the listing, such as on_sale. |
| `results[].bumped_at` | ISO 8601 timestamp with timezone offset indicating when the listing was last moved to the top of search results. |
| `results[].image_url` | URL to the primary thumbnail image for the item. |
| `results[].shipping_included` | Boolean indicating whether the seller includes shipping in the asking price. |
| `results[].trade_places` | Array of Korean neighborhood or district names where the seller accepts in-person trades. |
| `total_count` | Total number of listings matching the search criteria across all pages. |

### Notes

- At least one of query or category_id must be provided; category numbers can be looked up using [web-joongna/categories](categories.md).
- Results exclude reserved and sold items by default; set include_sold to true to include them.
- Filtering by region_code requires setting trade to in_person and using a 2-, 5-, or 10-digit Korean administrative code.
- For complete item descriptions, seller details, condition grades, and additional photos, pass a listing_id to [web-joongna/listing](listing.md).
- Data comes from Joongna and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/web-joongna/search.json`](../../../catalog/models/web-joongna/search.json) · Store page: https://www.sandbase.ai/model/web-joongna/search
