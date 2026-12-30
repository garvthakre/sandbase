# Recreation.gov Campground Availability API: pricing, parameters and code examples

`recreation/campground-availability` · data API · Recreation.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/recreation-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=recreation%2Fcampground-availability#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which nights and which sites are open at a campground in a given month; distinguish reserved from closed and not-yet-released.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fcampground-availability#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=recreation%2Fcampground-availability#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "recreation/campground-availability", "campground_id": "232447"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('recreation/campground-availability', {'campground_id': '232447'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("recreation/campground-availability", {
  "campground_id": "232447"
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
	result, err := c.Run(ctx, "recreation/campground-availability", sandbase.Params{
		"campground_id": "232447",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/recreation/campground-availability` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `loop` | string |  | Return only campsites in this loop (exact, case-insensitive).  |
| `month` | string |  | Month YYYY-MM (facility local calendar). Default: the current month (UTC). Pattern: ^[0-9]{4}-(0[1-9]\|1[0-2])$.  |
| `campsite_ids` | array |  | Return only these campsite ids.  |
| `campground_id` | string | yes | Recreation.gov campground id (digits), e.g. from `search`, or a pasted https://www.recreation.gov/camping/campgrounds/{id} URL.  |

## Details

Returns a month-long availability grid showing reservation statuses for every campsite in a Recreation.gov campground. Requests require a numeric campground ID or campground URL, with optional parameters for target month, specific campsite IDs, or loop name.

### Use cases

- Scan an entire campground across a specific month to find bookable nights.
- Distinguish between sites that are actively reserved, closed for the season, or not yet released for booking.
- Monitor specific campsite IDs in high-demand loops for last-minute cancellations.
- Aggregate daily reservation rates to determine the busiest dates at a campground.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/recreation/campground-availability" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"campground_id": "232447"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `campground_id` | string | Yes | Recreation.gov campground id (digits), e.g. from `search`, or a pasted https://www.recreation.gov/camping/campgrounds/{id} URL. |
| `campsite_ids` | array<string> | No | Return only these campsite ids. |
| `loop` | string | No | Return only campsites in this loop (exact, case-insensitive). |
| `month` | string | No | Month YYYY-MM (facility local calendar). Default: the current month (UTC). Pattern: ^[0-9]{4}-(0[1-9]/1[0-2])$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "campground_id": "232447",
  "campsite_count": 237,
  "campsites": [
    {
      "availability": {
        "2026-12-02": "Reserved",
        "2026-12-03": "Reserved",
        "2026-12-04": "Reserved",
        "2026-12-05": "Reserved",
        "2026-12-06": "Reserved",
        "2026-12-08": "Reserved",
        "2026-12-09": "Reserved",
        "2026-12-10": "Reserved",
        "2026-12-11": "Reserved",
        "2026-12-12": "Reserved",
        "2026-12-13": "Reserved",
        "2026-12-14": "Reserved",
        "2026-12-15": "Reserved",
        "2026-12-16": "Reserved",
        "2026-12-18": "Reserved",
        "2026-12-19": "Reserved",
        "2026-12-20": "Reserved",
        "2026-12-21": "Reserved",
        "2026-12-22": "Reserved",
        "2026-12-23": "Reserved",
        "2026-12-24": "Reserved",
        "2026-12-25": "Reserved",
        "2026-12-26": "Reserved",
        "2026-12-27": "Reserved",
        "2026-12-28": "Reserved",
        "2026-12-29": "Available",
        "2026-12-30": "Reserved",
        "2026-12-31": "Reserved"
      },
      "campsite_id": "105",
      "campsite_type": "STANDARD NONELECTRIC",
      "capacity_rating": "Single",
      "loop": "Upper Pines",
      "max_people": 6,
      "min_people": 0,
      "reserve_type": "Site-Specific",
      "site": "001",
      "status_counts": {
        "available": 1,
        "closed": 0,
        "not_reservable": 0,
        "not_yet_released": 0,
        "open": 0,
        "other": 0,
        "reserved": 27
      },
      "type_of_use": "Overnight"
    }
  ],
  "daily_counts": [
    {
      "counts": {
        "available": 0,
        "closed": 0,
        "not_reservable": 0,
        "not_yet_released": 0,
        "open": 0,
        "other": 0,
        "reserved": 45
      },
      "date": "2026-12-01"
    }
  ],
  "dates": [
    "2026-12-01"
  ],
  "month": "2026-12",
  "observed_at_ms": 1798473193037,
  "returned_count": 237,
  "source_url": "https://www.recreation.gov/camping/campgrounds/232447"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `campground_id` | The unique numerical identifier of the campground on Recreation.gov. |
| `campsite_count` | Total number of campsites associated with the campground. |
| `campsites[].campsite_id` | The unique numerical identifier for the individual campsite. |
| `campsites[].availability` | Key-value map of ISO dates (YYYY-MM-DD) to availability statuses such as Available, Reserved, Closed, Not Reservable, NYR, or Open. |
| `campsites[].status_counts` | Summary count of days within the queried month categorized by each availability status for this campsite. |
| `campsites[].loop` | Name of the campground loop or sub-area where the campsite is located. |
| `campsites[].max_people` | Maximum number of occupants allowed at the campsite. |
| `daily_counts[].counts` | Aggregated status counts across all campground sites for a single date. |
| `month` | The calendar month queried, formatted as YYYY-MM based on the facility's local time. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the availability data was captured. |

### Notes

- Input `campground_id` accepts either the numeric ID from [recreation/search](search.md) or a full Recreation.gov campground URL.
- The `month` parameter requires `YYYY-MM` format; omitting it defaults to the current month in UTC.
- If an invalid or non-existent `campground_id` is supplied, the API returns a `not_found` error response.
- Detailed campsite attributes can be cross-referenced using [recreation/campsites](campsites.md).
- Data comes from Recreation.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/recreation/campground-availability.json`](../../../catalog/models/recreation/campground-availability.json) · Store page: https://www.sandbase.ai/model/recreation/campground-availability
