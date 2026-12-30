# Wongnai Restaurant API: pricing, parameters and code examples

`wongnai/restaurant` · data API · Wongnai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wongnai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wongnai%2Frestaurant#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_restaurants, for the full profile of one restaurant.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Frestaurant#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Frestaurant#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wongnai/restaurant", "public_id": "120309Dg"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wongnai/restaurant', {'public_id': '120309Dg'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wongnai/restaurant", {
  "public_id": "120309Dg"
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
	result, err := c.Run(ctx, "wongnai/restaurant", sandbase.Params{
		"public_id": "120309Dg",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wongnai/restaurant` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A wongnai.com restaurant URL to read the public id from, e.g. `https://www.wongnai.com/restaurants/120309Dg-ข้าวซอยกะโหล้ง` (any sub page works). Pass exactly one of `public_id` or `url`.  |
| `public_id` | string |  | Wongnai public id of the restaurant, e.g. `120309Dg` (numeric id plus a two-letter suffix), as returned by search_restaurants. Pattern: ^[0-9]{1,12}[A-Za-z]{2}$.  |

## Details

Returns comprehensive profile data for a single restaurant on Wongnai, including names, categories, price range, coordinates, operating hours, ratings, and popular dishes. It requires either a Wongnai restaurant public ID or a full Wongnai restaurant page URL.

### Use cases

- Display detailed metadata, operating hours, and location coordinates on a restaurant profile page.
- Assess restaurant popularity using overall ratings, 1-to-5 star rating distributions, and bookmark counts.
- Showcase top-recommended dishes alongside photos and favorite counts without loading the full menu.
- Check current open/closed status and verify contact information such as phone numbers and social media links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wongnai/restaurant" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"public_id": "120309Dg"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `public_id` | string | No | Wongnai public id of the restaurant, e.g. `120309Dg` (numeric id plus a two-letter suffix), as returned by search_restaurants. Pattern: ^[0-9]{1,12}[A-Za-z]{2}$. |
| `url` | string | No | A wongnai.com restaurant URL to read the public id from, e.g. `https://www.wongnai.com/restaurants/120309Dg-ข้าวซอยกะโหล้ง` (any sub page works). Pass exactly one of `public_id` or `url`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Wongnai (wongnai.com)",
  "favourite_menus": [
    {
      "delivery_allowed": true,
      "description": null,
      "favourite_count": 38,
      "id": 176659,
      "name": "ข้าวซอยไก่",
      "offline_price": null,
      "out_of_stock": false,
      "photo": {
        "height": 1536,
        "id": "c63beae5f91c4fc6a7bee1b7ced2b817",
        "url": "https://img.wongnai.com/p/_-x_/2018/01/01/c63beae5f91c4fc6a7bee1b7ced2b817.jpg",
        "width": 1536
      },
      "photo_count": 14,
      "price": null,
      "url": "https://www.wongnai.com/restaurants/120309Dg-%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%A7%E0%B8%8B%E0%B8%AD%E0%B8%A2%E0%B8%81%E0%B8%B0%E0%B9%82%E0%B8%AB%E0%B8%A5%E0%..."
    }
  ],
  "language": "th",
  "market": "TH",
  "menu": {
    "item_count": 78,
    "updated_at": "2026-12-14T10:41:11+07:00",
    "url": "https://www.wongnai.com/restaurants/120309Dg-%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%A7%E0%B8%8B%E0%B8%AD%E0%B8%A2%E0%B8%81%E0%B8%B0%E0%B9%82%E0%B8%AB%E0%B8%A5%E0%..."
  },
  "observed_at_ms": 1798478233001,
  "official": false,
  "opening_date": null,
  "premium": false,
  "ranking": {
    "label": "อันดับ #2 จาก 2,850",
    "of": 2850,
    "rank": 2,
    "scope": "ร้านก๋วยเตี๋ยว ในจังหวัดเชียงใหม่"
  },
  "rating_distribution": {
    "five": 30,
    "four": 46,
    "one": 3,
    "three": 30,
    "two": 5
  },
  "restaurant": {
    "address": {
      "city": "เชียงใหม่",
      "city_id": 373,
      "district": "จอมทอง",
      "district_id": 391,
      "hint": "ข้างวัดพระธาตุจอมทอง",
      "street": "ตำบล ข่วงเปา อำเภอ จอมทอง",
      "sub_district": "บ้านหลวง"
    },
    "branch": null,
    "categories": [
      {
        "id": 30,
        "international_name": "Noodles",
        "name": "ก๋วยเตี๋ยว"
      }
    ],
    "closed": false,
    "contact": {
      "facebook": "https://www.facebook.com/pages/%E0%B8%A3%E0%B9%89%E0%B8%B2%E0%B8%99%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%A7%E0%B8%8B%E0%B8%AD%E0%B8%A2%E0%B8%81%E0%B8%B0%E0%B9%82...",
      "homepage": null,
      "instagram": null,
      "line": null,
      "phone": "087-189-2619",
      "phones": [
        "0871892619"
      ]
    },
    "delivery_available": false,
    "hours": [
      {
        "day": 1,
        "from": "06:00",
        "to": "17:00"
      }
    ],
    "id": 120309,
    "latitude": 18.435733861390332,
    "longitude": 98.68643399999996,
    "main_photo": {
      "height": 1024,
      "id": "fd92ffbcaf32492e96e6c8b8da68a082",
      "url": "https://img.wongnai.com/p/_-x_/2015/07/18/fd92ffbcaf32492e96e6c8b8da68a082.jpg",
      "width": 1024
    },
    "name": "ข้าวซอยกะโหล้ง",
    "name_english": null,
    "name_thai": "ข้าวซอยกะโหล้ง",
    "new_business": false,
    "pickup_available": false,
    "price_range": {
      "label": "ต่ำกว่า 100 บาท",
      "value": 1
    },
    "public_id": "120309Dg",
    "rating": 3.806500377928949,
    "statistic": {
      "bookmark_count": 249,
      "checkin_count": 53,
      "menu_count": 78,
      "photo_count": 726,
      "rating": 3.806500377928949,
      "rating_count": 115,
      "review_count": 85
    },
    "top_favourites": [
      "ข้าวซอยไก่"
    ],
    "url": "https://www.wongnai.com/restaurants/120309Dg-%E0%B8%82%E0%B9%89%E0%B8%B2%E0%B8%A7%E0%B8%8B%E0%B8%AD%E0%B8%A2%E0%B8%81%E0%B8%B0%E0%B9%82%E0%B8%AB%E0%B8%A5%E0%...",
    "verified_info": true,
    "verified_location": true,
    "working_hours_status": {
      "closing_soon": false,
      "message": "จะเปิดในเวลา 06:00",
      "open": false,
      "temporary_close_end_date": null,
      "temporary_close_start_date": null
    }
  },
  "source_url": "https://www.wongnai.com/restaurants/120309Dg"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `restaurant.public_id` | Wongnai public identifier for the restaurant, consisting of numbers followed by a two-letter suffix. |
| `restaurant.name` | Display name of the restaurant, usually in Thai. |
| `restaurant.categories[].name` | Category name assigned to the restaurant, such as cuisine type. |
| `restaurant.price_range.value` | Numeric tier representing the restaurant price band, paired with a descriptive label. |
| `restaurant.rating` | Average user rating score on a 5-point scale. |
| `rating_distribution` | Map containing the total count of user reviews scored from one to five stars. |
| `restaurant.working_hours_status.open` | Boolean flag indicating whether the venue is currently open based on its scheduled hours. |
| `favourite_menus[].name` | Name of a popular dish frequently marked as a favorite by users. |
| `ranking.rank` | Numeric rank of the venue within its category and geographic scope defined in ranking.scope. |

### Notes

- Pass exactly one of `public_id` or `url` in the request body.
- The `public_id` format follows `^[0-9]{1,12}[A-Za-z]{2}$` and can be retrieved using [wongnai/search-restaurants](search-restaurants.md).
- This endpoint provides summary metrics and favorite items; use [wongnai/restaurant-menu](restaurant-menu.md) for complete catalog pricing and [wongnai/restaurant-reviews](restaurant-reviews.md) for customer review texts.
- Data comes from Wongnai and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wongnai/restaurant.json`](../../../catalog/models/wongnai/restaurant.json) · Store page: https://www.sandbase.ai/model/wongnai/restaurant
