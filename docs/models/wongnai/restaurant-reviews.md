# Wongnai Restaurant Reviews API: pricing, parameters and code examples

`wongnai/restaurant-reviews` · data API · Wongnai · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wongnai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wongnai%2Frestaurant-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For review texts and dates of a restaurant found with search_restaurants.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Frestaurant-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wongnai%2Frestaurant-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wongnai/restaurant-reviews", "public_id": "120309Dg"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wongnai/restaurant-reviews', {'public_id': '120309Dg'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wongnai/restaurant-reviews", {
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
	result, err := c.Run(ctx, "wongnai/restaurant-reviews", sandbase.Params{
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

Same call via the path form: `POST /v1/api/wongnai/restaurant-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A wongnai.com restaurant URL to read the public id from, e.g. `https://www.wongnai.com/restaurants/120309Dg-ข้าวซอยกะโหล้ง` (any sub page works). Pass exactly one of `public_id` or `url`.  |
| `public_id` | string |  | Wongnai public id of the restaurant, e.g. `120309Dg` (numeric id plus a two-letter suffix), as returned by search_restaurants. Pattern: ^[0-9]{1,12}[A-Za-z]{2}$.  |

## Details

Returns the first page of up to 6 recent user reviews for a Wongnai restaurant, including review text, ratings, timestamps, photos, and reviewer profiles. It requires either the restaurant's alphanumeric public ID or its full Wongnai web URL.

### Use cases

- Displaying the latest customer feedback and star ratings on a restaurant detail page.
- Tracking mentioned favorite dishes and recommended dining occasions for a venue.
- Accessing user-uploaded food photos attached to recent reviews.
- Monitoring reviewer sentiment and overall review volume over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wongnai/restaurant-reviews" \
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
  "count": 6,
  "language": "th",
  "listed_total": 12,
  "market": "TH",
  "name": "ข้าวซอยกะโหล้ง",
  "observed_at_ms": 1798478235744,
  "public_id": "120309Dg",
  "reviews": [
    {
      "comment_count": 0,
      "favourites": [
        "หมูสะเต๊ะ"
      ],
      "helpful_votes": 1,
      "id": "54cc76522b1b4a50bc58e0fba8758479",
      "photo_count": 11,
      "photos": [
        {
          "height": 1440,
          "id": "cdc805ffca3c467dae8f787725fa79a4",
          "url": "https://img.wongnai.com/p/_-x_/2026/12/14/cdc805ffca3c467dae8f787725fa79a4.jpg",
          "width": 1920
        }
      ],
      "price_range": {
        "label": "ต่ำกว่า 100 บาท",
        "value": 1
      },
      "rating": 5,
      "reviewed_at": "2026-12-14T10:41:13+07:00",
      "reviewer": {
        "name": "กินไม่อ้วน 💋",
        "rank": "Principal",
        "url": "https://www.wongnai.com/users/f93a8ab490384e588615731f093d6ec9"
      },
      "source": "Wongnai for Android",
      "suitables": [
        "เพื่อนฝูง"
      ],
      "summary": "มาเชียงใหม่ ก่อนขึ้นดอยอินทนนท์ ต้องแวะร้านนี้",
      "text": "ข้าวซอย กะโหล้ง เป็นร้านอาหารเหนือชื่อดังของอำเภอจอมทอง ตั้งอยู่ริมทางถนนสายเชียงใหม่ - จอมทอง ก่อนแยกขึ้นดอยอินทนนท์ บรรยากาศบ้านๆ ในตำบลข่วงเปา ที่โดดเด่นด...",
      "updated_at": "2026-12-14T10:41:13+07:00",
      "url": "https://www.wongnai.com/reviews/54cc76522b1b4a50bc58e0fba8758479",
      "view_count": 0
    }
  ],
  "source_url": "https://www.wongnai.com/restaurants/120309Dg/reviews",
  "total_reviews": 85,
  "url": "https://www.wongnai.com/restaurants/120309Dg/reviews"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_reviews` | Total count of reviews published for this restaurant across all time. |
| `reviews[].rating` | User star rating for the restaurant on an integer scale from 1 to 5. |
| `reviews[].text` | Full textual content of the user review. |
| `reviews[].reviewed_at` | ISO 8601 timestamp with timezone offset indicating when the review was submitted. |
| `reviews[].favourites[]` | Names of specific menu dishes highlighted as favorites by the reviewer. |
| `reviews[].suitables[]` | Occasion tags selected by the reviewer, such as family, friends, or couples. |
| `reviews[].reviewer.name` | Public display name of the user who submitted the review. |
| `reviews[].photos[].url` | Direct HTTPS URL to a photo uploaded as part of the review. |

### Notes

- Pass exactly one parameter: either `public_id` (obtained via [wongnai/search-restaurants](search-restaurants.md)) or `url`.
- Results are limited to the first page of 6 reviews; pagination is not supported.
- For broader restaurant details, opening hours, or contact info, use [wongnai/restaurant](restaurant.md).
- Data comes from Wongnai and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wongnai/restaurant-reviews.json`](../../../catalog/models/wongnai/restaurant-reviews.json) · Store page: https://www.sandbase.ai/model/wongnai/restaurant-reviews
