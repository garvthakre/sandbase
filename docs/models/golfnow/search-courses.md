# GolfNow US Search Courses API: pricing, parameters and code examples

`golfnow/search-courses` · data API · GolfNow US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/golfnow-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=golfnow%2Fsearch-courses#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a `facility_id` from a course name; every id-keyed function needs one.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Fsearch-courses#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Fsearch-courses#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "golfnow/search-courses", "query": "Dubsdread Golf Course"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('golfnow/search-courses', {'query': 'Dubsdread Golf Course'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("golfnow/search-courses", {
  "query": "Dubsdread Golf Course"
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
	result, err := c.Run(ctx, "golfnow/search-courses", sandbase.Params{
		"query": "Dubsdread Golf Course",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/golfnow/search-courses` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum courses, 1-25 (default 10).  |
| `query` | string | yes | Course name or part of it, 1-100 characters.  |

## Details

This API searches the GolfNow course directory by name to return matching golf facilities in the United States. It requires a text query containing a full or partial course name and accepts an optional limit parameter to control result count. Responses include facility identifiers, physical addresses, contact information, tee-time booking policies, and available rate sets.

### Use cases

- Resolve a golf course name into a facility_id required by downstream tee-time endpoints.
- Look up street addresses, phone numbers, and official websites for specific golf courses.
- Inspect booking policies and restriction notices before presenting reservations to users.
- Retrieve active rate sets and applicable local tax rates for a golf facility.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/golfnow/search-courses" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 10, "query": "Dubsdread Golf Course"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum courses, 1-25 (default 10). |
| `query` | string | Yes | Course name or part of it, 1-100 characters. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "country": "US",
  "courses": [
    {
      "address": {
        "city": "Orlando",
        "country_code": "US",
        "line1": "549 West Par Street",
        "postal_code": "32804",
        "state": null,
        "state_code": "FL"
      },
      "aliases": [
        {
          "id": 18736,
          "name": "Dubstread"
        }
      ],
      "company_name": "Dubsdread Golf Course",
      "currency": "USD",
      "detail_url": "https://www.golfnow.com/courses/1028365-dubsdread-golf-course-details",
      "display_name": "Dubsdread Golf Course, Orlando, FL, US",
      "facility_id": 877,
      "information": "**ATTENTION GOLFERS**\nThe driving range is closed until further notice.\n\nGREAT SPECIAL AVAILABLE TO NON-RESIDENTS AS WELL AS RESIDENTS OF FL!\n\nTAX NOT INCLUD...",
      "is_active": true,
      "is_trade_course": false,
      "name": "Dubsdread Golf Course",
      "phone": "407-246-2551",
      "product_review_id": 1028365,
      "rate_sets": [
        {
          "holes": 18,
          "is_active": false,
          "is_restricted": false,
          "name": "Dubsdread**",
          "rate_set_id": 1646,
          "restriction_message": null,
          "tax_percentage": 6.5,
          "type": "Course"
        }
      ],
      "seo_name": "1028365-dubsdread-golf-course",
      "tags": [],
      "tax_percentage": null,
      "tee_time_policy": "All golfers must sign a Hold Harmless agreement during the check-in process in order to be permitted to play.\nIf you wish to cancel your reservation, Dubsdre...",
      "timezone_offset_hours": -5,
      "url": "https://www.golfnow.com/tee-times/facility/877/search",
      "website": "http://www.golfdubsdread.com"
    }
  ],
  "observed_at_ms": 1798478246247,
  "query": "Dubsdread Golf Course",
  "source": "golfnow.com"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of matching courses returned in the response array. |
| `courses[].facility_id` | The unique integer identifier for the facility, used as an input parameter across other facility-level endpoints. |
| `courses[].address.line1` | The primary street address of the golf course. |
| `courses[].timezone_offset_hours` | The course location's standard time zone offset from UTC in hours. |
| `courses[].tee_time_policy` | Plain text cancellation terms, check-in requirements, and player policies enforced by the facility. |
| `courses[].rate_sets[].rate_set_id` | Unique integer identifier for a specific pricing package or booking tier. |
| `courses[].rate_sets[].tax_percentage` | The tax rate applied to tee times under this rate set, expressed as a percentage. |
| `courses[].rate_sets[].restriction_message` | Text explaining eligibility requirements for the rate set, such as resident status, or null if unrestricted. |

### Notes

- The query parameter accepts a course name string between 1 and 100 characters.
- The limit parameter controls the maximum number of returned facilities from 1 to 25, defaulting to 10.
- Use the returned facility_id to fetch scheduling and booking options via [golfnow/facility-tee-times](facility-tee-times.md) or [golfnow/facility-day-summaries](facility-day-summaries.md).
- Data comes from GolfNow US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/golfnow/search-courses.json`](../../../catalog/models/golfnow/search-courses.json) · Store page: https://www.sandbase.ai/model/golfnow/search-courses
