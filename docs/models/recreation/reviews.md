# Recreation.gov Reviews API: pricing, parameters and code examples

`recreation/reviews` · data API · Recreation.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/recreation-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=recreation%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read what visitors said about a campground_id or campsite_id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "recreation/reviews", "location_id": "105", "location_type": "Campsite"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('recreation/reviews', {'location_id': '105', 'location_type': 'Campsite'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("recreation/reviews", {
  "location_id": "105",
  "location_type": "Campsite"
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
	result, err := c.Run(ctx, "recreation/reviews", sandbase.Params{
		"location_id": "105",
		"location_type": "Campsite",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/recreation/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | `next_cursor` from the previous page.  |
| `rating` | number |  | Only reviews with this star rating.  |
| `page_size` | number |  | Reviews per page (1-50).  |
| `location_id` | string | yes | Campground or campsite id (digits). Pattern: ^[0-9]{1,12}$.  |
| `location_type` | string | yes | Location type.  |

## Details

Returns public visitor reviews for a specific campground or individual campsite, ordered from most recent to oldest. It requires a numeric location identifier and location type, with optional parameters to filter by star rating and control pagination.

### Use cases

- Display recent visitor feedback and star ratings on a campsite detail page.
- Evaluate reported mobile cell carrier coverage and signal strength across specific campsites.
- Filter for negative or low-star reviews to identify recurring maintenance issues at a campground.
- Collect accessibility ratings and stay dates to assess facilities for disabled visitors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/recreation/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location_id": "105", "location_type": "Campsite"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous page. |
| `location_id` | string | Yes | Campground or campsite id (digits). Pattern: ^[0-9]{1,12}$. |
| `location_type` | string | Yes | Location type. |
| `page_size` | number | No | Reviews per page (1-50). |
| `rating` | number | No | Only reviews with this star rating. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "location_id": "105",
  "location_type": "Campsite",
  "next_cursor": "eyJjcmVhdGVkX2F0Ijp7IlZhbHVlIjoiMjAyNC0wMy0wNVQwOToxODoxNy4xOTM1NDkyNjRaIn0sImlkIjp7IlZhbHVlIjoiODVlN2I4NmUtODgzNC00ODI0LTg4OTMtN2RmNDFhOWFiYzQ5In0sImxvY2F0a...",
  "observed_at_ms": 1798476580220,
  "page_size": 10,
  "reviews": [
    {
      "accessibility_rating": 5,
      "cell_coverage": [
        {
          "carrier": "T-Mobile",
          "rating": 2
        }
      ],
      "created_at": "2026-05-04T00:12:12.443020607Z",
      "helpful_votes": 0,
      "id": "de9986bf-1447-4e13-a105-bdb1ba85db6f",
      "location_description": "001, Upper Pines( STANDARD NONELECTRIC )",
      "location_id": "105",
      "location_type": "Campsite",
      "not_helpful_votes": 0,
      "parent_location_id": "232447",
      "rating": 5,
      "review": "Beautiful campsite! Did not have neighbors for most of our stay, and then bathrooms were very clean. There is also a drinking water station and a water waste...",
      "stay": {
        "end_date": "2026-04-27",
        "start_date": "2026-04-23"
      }
    }
  ],
  "source_url": "https://www.recreation.gov/camping/campsites/105"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_cursor` | Opaque pagination token to pass into the cursor parameter of the subsequent request. |
| `reviews[].id` | Unique UUID identifying the specific review. |
| `reviews[].created_at` | UTC timestamp when the review was submitted, in ISO 8601 format. |
| `reviews[].rating` | Overall visitor rating on a scale from 1 to 5 stars. |
| `reviews[].accessibility_rating` | Visitor rating for site accessibility, or null if not rated. |
| `reviews[].cell_coverage[].carrier` | Name of the mobile network provider reported by the reviewer. |
| `reviews[].cell_coverage[].rating` | Signal quality rating reported for the carrier on an integer scale. |
| `reviews[].review` | Full text content of the visitor's review. |
| `reviews[].stay.start_date` | Arrival date of the reviewer's stay in YYYY-MM-DD format. |
| `reviews[].parent_location_id` | Numeric ID of the parent facility or campground containing this campsite. |

### Notes

- Pagination uses cursor-based tokens; pass the returned next_cursor value into the cursor parameter of the next request.
- An unrecognized location_id returns a not_found error on the first page, whereas a valid location with zero reviews returns an empty reviews array.
- Reviewer names and personal identities are omitted from all review records.
- To retrieve facility metadata or find location IDs before querying reviews, use [recreation/campsite](campsite.md) or [recreation/campground](campground.md).
- Data comes from Recreation.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/recreation/reviews.json`](../../../catalog/models/recreation/reviews.json) · Store page: https://www.sandbase.ai/model/recreation/reviews
