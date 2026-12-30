# GolfNow US Course Detail API: pricing, parameters and code examples

`golfnow/course-detail` · data API · GolfNow US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/golfnow-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=golfnow%2Fcourse-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details for one `facility_id`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Fcourse-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Fcourse-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "golfnow/course-detail", "facility_id": 877}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('golfnow/course-detail', {'facility_id': 877})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("golfnow/course-detail", {
  "facility_id": 877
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
	result, err := c.Run(ctx, "golfnow/course-detail", sandbase.Params{
		"facility_id": 877,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/golfnow/course-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A golfnow.com course URL (`/courses/{productReviewId}-{slug}-details`) or facility URL (`/tee-times/facility/{id}-{slug}/search`).  |
| `facility_id` | number |  | GolfNow facility id. Give exactly one of `facility_id`, `product_review_id`, `url`.  |
| `product_review_id` | number |  | The course page key (`productReviewId` / `reviewId` from `search_courses`, `courses_near`, `course_reviews`); may be negative.  |

## Details

The GolfNow US Course Detail API retrieves comprehensive facility and course profiles, including address, contact information, score statistics, amenities, tee box specifications, and review breakdowns. Requests require exactly one identifier: a numeric facility ID, a product review ID, or a GolfNow course or facility URL. It does not return real-time tee time availability.

### Use cases

- Displaying course statistics, yardage, and tee box ratings on a golf booking directory.
- Checking facility amenities such as driving ranges, rental equipment, and dress codes prior to a visit.
- Displaying aggregated customer review metrics and AI-generated highlight summaries for a specific golf course.
- Populating mapping and navigation applications with geographic coordinates and physical addresses of golf facilities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/golfnow/course-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facility_id": 877}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `facility_id` | number | No | GolfNow facility id. Give exactly one of `facility_id`, `product_review_id`, `url`. |
| `product_review_id` | number | No | The course page key (`productReviewId` / `reviewId` from `search_courses`, `courses_near`, `course_reviews`); may be negative. |
| `url` | string | No | A golfnow.com course URL (`/courses/{productReviewId}-{slug}-details`) or facility URL (`/tee-times/facility/{id}-{slug}/search`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "Orlando",
    "country_code": "US",
    "line1": "549 West Par Street",
    "postal_code": "32804",
    "state": "Florida",
    "state_code": "FL"
  },
  "average_rating": 4.534,
  "closure": null,
  "country": "US",
  "course_statistics": {
    "holes": 18,
    "par": 70,
    "rating": null,
    "slope": null,
    "yardage": 6153
  },
  "courses": [
    {
      "amenities": {
        "credit_cards": "VISA, MasterCard Welcomed",
        "dress_code": "Shirts must be worn at all times.",
        "driving_range": true,
        "fivesomes_allowed": false,
        "metal_spikes_allowed": false,
        "pitching_chipping_area": true,
        "putting_green": true,
        "rental_carts": true,
        "rental_clubs": true,
        "teaching_pro": true,
        "walking_allowed": true
      },
      "architects": [],
      "fairways": "Bermuda Grass",
      "greens": "Bermuda Grass",
      "name": "Dubsdread Golf Course",
      "season": "Year round",
      "tees": [
        {
          "length": "6153",
          "name": "Black",
          "par": "70",
          "rating": "70.0",
          "slope": "123",
          "units": "yards"
        }
      ],
      "year_built": "1923"
    }
  ],
  "description_html": "<p>Located just minutes from downtown Orlando, Dubsdread features the oldest public layout in the area, originally designed in 1923 and renovated in 2008.  T...",
  "detail_url": "https://www.golfnow.com/courses/1028365-dubsdread-golf-course-details",
  "facility_id": 877,
  "has_hot_deal": false,
  "has_member_pricing": true,
  "image_url": "https://exddilid.cdn.imgeng.in/app/ttf/image/hdm/877.jpg",
  "information": "**ATTENTION GOLFERS**\nThe driving range is closed until further notice.\n\nGREAT SPECIAL AVAILABLE TO NON-RESIDENTS AS WELL AS RESIDENTS OF FL!\n\nTAX NOT INCLUD...",
  "is_active": true,
  "is_private": false,
  "latitude": 28.582455,
  "longitude": -81.386986,
  "name": "Dubsdread Golf Course",
  "observed_at_ms": 1798478239190,
  "phone": "407-246-2551",
  "policies": null,
  "product_review_id": 1028365,
  "recommended_percent": 95,
  "review_count": 1761,
  "review_stats": {
    "conditions": 4.3795996,
    "difficulty": 3.3754165,
    "facilities": 4.5960755,
    "layout": 4.571256,
    "overall_rating": 4.4979525,
    "pace": 4.2692995,
    "ratings_count": 1788,
    "recommended_count": 1691,
    "recommended_percentage": 95.793304,
    "staff": 4.791803,
    "value": 4.5578213
  },
  "review_summaries": [
    {
      "based_on_reviews": 50,
      "category": "courseHighlights",
      "generated_on": "2/27/26",
      "summary": "Dubsdread's greens consistently rank among Orlando's best, rolling quick and true even under heavy traffic and wet conditions. Exceptionally friendly staff a..."
    }
  ],
  "seo_name": "877-dubsdread-golf-course",
  "source": "golfnow.com",
  "tags": [
    "EZL"
  ],
  "timezone_offset_hours": -5,
  "url": "https://www.golfnow.com/tee-times/facility/877-dubsdread-golf-course/search",
  "website": "http://www.golfdubsdread.com"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facility_id` | The unique numerical identifier for the GolfNow facility. |
| `address.line1` | The primary street address of the golf facility. |
| `course_statistics.yardage` | Total yardage of the course across all holes as an integer. |
| `courses[].amenities.driving_range` | Boolean indicator showing whether a driving range is available on site. |
| `courses[].tees[].slope` | The USGA slope rating for the specified tee box as a string. |
| `review_stats.overall_rating` | Average user rating score on a 5-point scale. |
| `review_summaries[].summary` | An AI-generated text summary highlighting common feedback from recent reviews. |
| `information` | Facility-posted notices, seasonal alerts, or maintenance announcements. |
| `timezone_offset_hours` | The facility's local standard time offset from UTC in hours. |

### Notes

- You must provide exactly one lookup parameter: `facility_id`, `product_review_id`, or `url`.
- The `product_review_id` value corresponds to the `productReviewId` or `reviewId` returned by endpoints like [golfnow/search-courses](search-courses.md) and can be negative.
- This endpoint does not return live tee times or pricing; use [golfnow/facility-tee-times](facility-tee-times.md) to retrieve bookable time slots.
- Data comes from GolfNow US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/golfnow/course-detail.json`](../../../catalog/models/golfnow/course-detail.json) · Store page: https://www.sandbase.ai/model/golfnow/course-detail
