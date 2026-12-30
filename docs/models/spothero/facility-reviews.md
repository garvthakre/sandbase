# SpotHero parking Facility Reviews API: pricing, parameters and code examples

`spothero/facility-reviews` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Ffacility-reviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read what customers say about a facility found by a search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Ffacility-reviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Ffacility-reviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/facility-reviews", "facility_id": "100339"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/facility-reviews', {'facility_id': '100339'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/facility-reviews", {
  "facility_id": "100339"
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
	result, err := c.Run(ctx, "spothero/facility-reviews", sandbase.Params{
		"facility_id": "100339",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spothero/facility-reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `facility_id` | string | yes | SpotHero facility id (`facility_id` from a search result). Pattern: ^[0-9]{1,12}$.  |

## Details

This API returns customer reviews and ratings for a designated SpotHero parking facility, sorted with the newest reviews first. Each entry includes the star rating, optional written comment, one-tap feedback prompts, submission date, and rental details like vehicle make and venue. It requires a numeric facility ID and accepts an optional page number.

### Use cases

- Display customer ratings and feedback on parking location profile pages.
- Evaluate common facility attributes such as entry convenience using selected review prompts.
- Inspect vehicle compatibility by reviewing the makes and models customers park at the location.
- Track customer satisfaction trends over time for parking tied to specific event venues.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/facility-reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facility_id": "100339"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `facility_id` | string | Yes | SpotHero facility id (`facility_id` from a search result). Pattern: ^[0-9]{1,12}$. |
| `page` | number | No | Page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "facility_id": "100339",
  "next_page": 2,
  "observed_at_ms": 1798476539866,
  "page": 1,
  "review_count": 10,
  "reviews": [
    {
      "comment": null,
      "created": "2026-12-27T21:24:10.279971-06:00",
      "prompts": [
        "Clear instructions"
      ],
      "rental": {
        "ends": "2026-12-27T19:00:00-06:00",
        "rental_type": "daily",
        "starts": "2026-12-27T12:00:00-06:00",
        "vehicle": "Honda Civic",
        "venue": "United Center"
      },
      "review_id": "16071441",
      "star_rating": 5
    }
  ],
  "source_url": "https://spothero.com/api/v1/reviews/?facility_id=100339&page=1",
  "total_count": 805
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facility_id` | The unique identifier of the parking facility. |
| `next_page` | The page number for the subsequent batch of reviews, or null if no further pages exist. |
| `total_count` | The total number of reviews recorded for this facility. |
| `reviews[].review_id` | The unique identifier for the review entry. |
| `reviews[].star_rating` | The review score given by the customer, typically an integer from 1 to 5. |
| `reviews[].comment` | User-submitted text feedback, or null if the user only submitted ratings or prompts. |
| `reviews[].prompts[]` | Standardized feedback phrases selected by the reviewer, such as 'Clear instructions' or 'Easy enter & exit'. |
| `reviews[].created` | ISO 8601 timestamp with timezone offset indicating when the review was posted. |
| `reviews[].rental.vehicle` | The make and model of the vehicle parked during the reservation. |
| `reviews[].rental.venue` | The name of the nearby destination or venue associated with the parking rental. |

### Notes

- The facility_id must be a numeric string up to 12 digits, such as the IDs returned by [spothero/search-parking](search-parking.md).
- Results are paginated at 10 reviews per page; requesting a page number past the end returns not_found.
- Reviewer identities are anonymized and not included in review objects.
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/facility-reviews.json`](../../../catalog/models/spothero/facility-reviews.json) · Store page: https://www.sandbase.ai/model/spothero/facility-reviews
