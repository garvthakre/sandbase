# Wongnai Search Restaurants API: pricing, parameters and code examples

`wongnai/search-restaurants` · data API · Wongnai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wongnai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wongnai%2Fsearch-restaurants#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find restaurants in a Thai city (Bangkok 1 or 9681, Chiang Mai 373, Phuket 843; see regions) and get the `public_id` that restaurant, restaurant_menu, restaurant_reviews and restaurant_photos take.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Fsearch-restaurants#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Fsearch-restaurants#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wongnai/search-restaurants", "query": "ส้มตำ", "region_id": 1}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wongnai/search-restaurants', {'query': 'ส้มตำ', 'region_id': 1})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wongnai/search-restaurants", {
  "query": "ส้มตำ",
  "region_id": 1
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
	result, err := c.Run(ctx, "wongnai/search-restaurants", sandbase.Params{
		"query": "ส้มตำ",
		"region_id": 1,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wongnai/search-restaurants` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number (`page.number`), 10 results per page.  |
| `sort` | string |  | Wongnai sort (`sort.type`): relevance (default, omitted from the URL), rating = 1, reviews = 2, distance = 3 (site default centre), newest = 4.  |
| `query` | string |  | Free-text keyword (`q`): dish, restaurant name or cuisine, Thai or English.  |
| `region_id` | number |  | Wongnai region id (`regions`): a city, district or neighbourhood id from regions, e.g. 373 Chiang Mai, 9681 Bangkok metropolitan.  |
| `category_ids` | array |  | Restrict to these Wongnai category ids (`categories`), from categories.  |
| `price_ranges` | array |  | Restrict to these price bands (`features.priceRanges`), 1 = cheapest .. 5.  |

## Details

This API returns a paginated list of restaurants from Wongnai matching specific keywords, regions, categories, and price ranges. Each result includes the establishment's identifiers, names in Thai and English, contact details, operating hours, ratings, and location coordinates. It requires at least a search query or a region ID to locate matching venues.

### Use cases

- Find restaurants serving specific dishes or cuisines across cities in Thailand.
- Retrieve unique public restaurant identifiers required to query detailed menus and reviews.
- Filter dining venues by geographic region, price tier, and category tags.
- Check current operating status, operating hours, and location coordinates for local eateries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wongnai/search-restaurants" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "ส้มตำ", "region_id": 1}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_ids` | array<number> | No | Restrict to these Wongnai category ids (`categories`), from categories. |
| `page` | number | No | Page number (`page.number`), 10 results per page. |
| `price_ranges` | array<number> | No | Restrict to these price bands (`features.priceRanges`), 1 = cheapest .. 5. |
| `query` | string | No | Free-text keyword (`q`): dish, restaurant name or cuisine, Thai or English. |
| `region_id` | number | No | Wongnai region id (`regions`): a city, district or neighbourhood id from regions, e.g. 373 Chiang Mai, 9681 Bangkok metropolitan. |
| `sort` | string | No | Wongnai sort (`sort.type`): relevance (default, omitted from the URL), rating = 1, reviews = 2, distance = 3 (site default centre), newest = 4. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Wongnai (wongnai.com)",
  "count": 10,
  "items": [
    {
      "address": {
        "city": "กรุงเทพมหานคร",
        "city_id": 1,
        "district": "วัฒนา",
        "district_id": 178,
        "hint": null,
        "street": "341/1, ซอยทองหล่อ 17 คลองตันเหนือ วัฒนา กรุงเทพมหานคร",
        "sub_district": "คลองตันเหนือ"
      },
      "branch": null,
      "categories": [
        {
          "id": 49,
          "international_name": "Southern Food",
          "name": "อาหารใต้"
        }
      ],
      "closed": false,
      "contact": {
        "facebook": null,
        "homepage": null,
        "instagram": null,
        "line": null,
        "phone": "027125665",
        "phones": [
          "027125665"
        ]
      },
      "delivery_available": true,
      "hours": [
        {
          "day": 1,
          "from": "10:00",
          "to": "20:00"
        }
      ],
      "id": 12178,
      "latitude": 13.735402892979,
      "longitude": 100.58164314815,
      "main_photo": {
        "height": 1000,
        "id": "afd0d817270d4d88afad20a66f1fd925",
        "url": "https://img.wongnai.com/p/_-x_/2018/04/29/afd0d817270d4d88afad20a66f1fd925.jpg",
        "width": 1500
      },
      "name": "ข้าวจ้าว",
      "name_english": "Khao Jao",
      "name_thai": "ข้าวจ้าว",
      "new_business": false,
      "pickup_available": true,
      "price_range": {
        "label": "251 - 500 บาท",
        "value": 3
      },
      "public_id": "12178Wo",
      "rating": 4.035602328705777,
      "statistic": {
        "bookmark_count": 2624,
        "checkin_count": null,
        "menu_count": null,
        "photo_count": 1597,
        "rating": 4.035602328705777,
        "rating_count": 336,
        "review_count": 256
      },
      "top_favourites": [
        "แกงเหลืองไหลบัวกุ้ง"
      ],
      "url": "https://www.wongnai.com/restaurants/khaojao",
      "verified_info": true,
      "verified_location": true,
      "working_hours_status": {
        "closing_soon": false,
        "message": "จะเปิดในเวลา 10:00",
        "open": false,
        "temporary_close_end_date": "2027-01-04T23:59:59+07:00",
        "temporary_close_start_date": "2026-12-31T00:00:00+07:00"
      }
    }
  ],
  "language": "th",
  "market": "TH",
  "next_page": 2,
  "observed_at_ms": 1798478243077,
  "page": 1,
  "page_size": 10,
  "query": "ส้มตำ",
  "region": {
    "id": 1,
    "name": "กรุงเทพมหานคร",
    "name_english": "Bangkok",
    "url": "bangkok"
  },
  "source_url": "https://www.wongnai.com/restaurants?regions=1&q=%E0%B8%AA%E0%B9%89%E0%B8%A1%E0%B8%95%E0%B8%B3&page.number=1&page.size=10",
  "total_pages": 3577,
  "total_results": 35762
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].public_id` | Unique alphanumeric identifier for the restaurant, required by related detail and review endpoints. |
| `items[].name_thai` | The official Thai name of the restaurant. |
| `items[].rating` | Average user rating of the restaurant on a 5-point scale. |
| `items[].price_range.value` | Numeric tier representing the price range, scaled from 1 (cheapest) to 5. |
| `items[].address.street` | Full street-level address text in Thai. |
| `items[].latitude` | Latitude coordinate of the restaurant's location in decimal degrees. |
| `items[].working_hours_status.open` | Boolean indicating whether the restaurant is currently open for business. |
| `items[].top_favourites[]` | List of the most popular and frequently ordered dish names at the venue. |
| `items[].statistic.review_count` | Total number of written customer reviews submitted for the restaurant. |
| `count` | Total number of restaurant items returned in the current response page. |

### Notes

- Search queries (`query`) accept free-text input in either English or Thai.
- Results are paginated at 10 items per page using the `page` parameter.
- Filter values such as `region_id` and `category_ids` correspond to identifiers retrieved from [wongnai/regions](regions.md) and [wongnai/categories](categories.md).
- Use the returned `public_id` string to query detailed profiles in [wongnai/restaurant](restaurant.md).
- Data comes from Wongnai and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wongnai/search-restaurants.json`](../../../catalog/models/wongnai/search-restaurants.json) · Store page: https://www.sandbase.ai/model/wongnai/search-restaurants
