# Hipcamp Land API: pricing, parameters and code examples

`hipcamp/land` · data API · Hipcamp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hipcamp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hipcamp%2Fland#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_lands or a pasted hipcamp.com/land URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fland#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fland#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hipcamp/land", "masked_id": "v1qhzdl7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hipcamp/land', {'masked_id': 'v1qhzdl7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hipcamp/land", {
  "masked_id": "v1qhzdl7"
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
	result, err := c.Run(ctx, "hipcamp/land", sandbase.Params{
		"masked_id": "v1qhzdl7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hipcamp/land` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A hipcamp.com land page URL (…/land/<state>-<slug>-<maskedId>).  |
| `masked_id` | string |  | Hipcamp land maskedId, the 8-character token at the end of a land URL (…-v1qhzdl7). Pattern: ^[a-z0-9]{6,12}$.  |

## Details

This API retrieves detailed metadata for a single Hipcamp land listing, including host information, property amenities, review summaries, and individual campsite details. It requires either the listing's masked identifier or a direct hipcamp.com land URL. Returned pricing reflects baseline, undated one-night estimates.

### Use cases

- Displaying complete property details, rules, and host information on a campground profile page.
- Listing all bookable sub-sites and accommodation types within a specific property.
- Extracting categorized amenity lists such as terrain, potable water, and pet allowances for search indexing.
- Evaluating user sentiment through aggregated review topics and recommendation percentages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hipcamp/land" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"masked_id": "v1qhzdl7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `masked_id` | string | No | Hipcamp land maskedId, the 8-character token at the end of a land URL (…-v1qhzdl7). Pattern: ^[a-z0-9]{6,12}$. |
| `url` | string | No | A hipcamp.com land page URL (…/land/<state>-<slug>-<maskedId>). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "acreage": 45,
  "amenities": {
    "activities": [],
    "basic": [
      {
        "description": null,
        "name": "Picnic table",
        "slug": "picnic-table"
      }
    ],
    "core": [
      {
        "description": "We have a $15 pet fee, please add through the extras feature!",
        "name": "Pets",
        "slug": "pets"
      }
    ],
    "rv": [],
    "terrain": [
      {
        "description": null,
        "name": "Forest",
        "slug": "forest"
      }
    ]
  },
  "available_filters": [
    "instant-book"
  ],
  "bookings_count": 383,
  "campsite_count": 4,
  "city": "Colfax Springs",
  "country": "United States",
  "county": "Tuolumne",
  "external_booking_url": null,
  "host": {
    "member_since": "2024-06-01T10:27:08-07:00",
    "name": "Liza And Tom M.",
    "response_rate": null,
    "response_time": null
  },
  "id": "195109",
  "is_bookable": true,
  "is_external": false,
  "latitude": 37.82253247862765,
  "longitude": -120.0196216543665,
  "masked_id": "v1qhzdl7",
  "max_booking_window_months": 12,
  "max_site_capacity": 6,
  "min_price_per_night": {
    "amount": 144,
    "currency": "USD",
    "formatted": "$144.00"
  },
  "name": "Nolla A-Frames Near Yosemite",
  "observed_at_ms": 1798476566111,
  "overview": "Off-Grid A-Frame Glamping Near Yosemite 🌄🛖\n\nTucked just 15 miles east of Groveland and about 20 minutes from the Yosemite National Park entrance, our modern ...",
  "recommends_count": 208,
  "recommends_percentage": 97,
  "review_summaries": [
    {
      "negative_reviews": 1,
      "positive_reviews": 6,
      "summary": "A hot shower feels pretty good after a long day in Yosemite. The showers are at the sister property across the highway, and the bathhouse is clean. There are...",
      "topic": "Bathroom",
      "total_reviews": 7
    }
  ],
  "reviews_count": 175,
  "sites": [
    {
      "accommodation_keys": [
        "house"
      ],
      "accommodation_type": "a-frame",
      "advance_notice_hours": 12,
      "base_capacity": 2,
      "campground_id": "357101",
      "campsites_count": 1,
      "id": "1067082",
      "is_instant_bookable": true,
      "latitude": 37.822534073681,
      "longitude": -120.020760239249,
      "max_capacity": 3,
      "max_nights": 29,
      "min_nights": 1,
      "name": "Cabin 1",
      "overview": "Cabin 1 is our most accessible site, while still offering plenty of privacy and quiet. It is a short drive to this site, and offers beautiful views, a picnic...",
      "price_per_night": {
        "amount": 144,
        "formatted": "$144.00",
        "symbol": "$"
      }
    }
  ],
  "state": "California",
  "state_code": "CA",
  "status": "LIVE",
  "structure_count": 4,
  "url": "https://www.hipcamp.com/en-US/land/california-nolla-a-frames-near-yosemite-v1qhzdl7",
  "uuid": "92039c6a-49e5-48ed-86c2-c51e02d19e24"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `masked_id` | The unique 6- to 12-character alphanumeric identifier for the property found at the end of its URL. |
| `campsite_count` | The total number of individual campsites or structures available on the property. |
| `min_price_per_night.amount` | The lowest baseline nightly rate available across all sites on the property, denominated in the specified currency. |
| `host.member_since` | An ISO 8601 timestamp with a UTC offset showing when the host account was created. |
| `amenities.core[]` | Standard essential facilities available on the land, including a name, slug, and optional descriptive notes. |
| `review_summaries[].topic` | The subject category of the aggregated review summary, such as Bathroom, Pets, or Privacy. |
| `sites[].base_capacity` | The base number of guests included in the standard site price before extra-person fees apply. |
| `sites[].price_per_night.amount` | The estimated undated single-night rate for the specific site. |

### Notes

- You can identify the property using either the 8-character `masked_id` parameter or the full page `url`.
- The nightly prices returned in this endpoint are general estimates; for date-specific availability and exact quotes, use [hipcamp/land-sites](land-sites.md).
- To retrieve paginated guest reviews instead of aggregated review summaries, call [hipcamp/land-reviews](land-reviews.md).
- Data comes from Hipcamp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hipcamp/land.json`](../../../catalog/models/hipcamp/land.json) · Store page: https://www.sandbase.ai/model/hipcamp/land
