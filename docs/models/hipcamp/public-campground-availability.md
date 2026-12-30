# Hipcamp Public Campground Availability API: pricing, parameters and code examples

`hipcamp/public-campground-availability` · data API · Hipcamp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hipcamp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hipcamp%2Fpublic-campground-availability#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After autocomplete returns a campground_public result; pass its numeric id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fpublic-campground-availability#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fpublic-campground-availability#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hipcamp/public-campground-availability", "campground_id": "125", "end_date": "2027-07-14", "start_date": "2027-07-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hipcamp/public-campground-availability', {'campground_id': '125', 'end_date': '2027-07-14', 'start_date': '2027-07-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hipcamp/public-campground-availability", {
  "campground_id": "125",
  "end_date": "2027-07-14",
  "start_date": "2027-07-01"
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
	result, err := c.Run(ctx, "hipcamp/public-campground-availability", sandbase.Params{
		"campground_id": "125",
		"end_date": "2027-07-14",
		"start_date": "2027-07-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hipcamp/public-campground-availability` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end_date` | string | yes | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string | yes | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `campground_id` | string | yes | Numeric public campground id (autocomplete type campground_public). Pattern: ^[0-9]{1,12}$.  |

## Details

This API returns daily campsite availability and status for government-run campgrounds over a specified date range. It requires a numeric public campground identifier alongside start and end calendar dates in YYYY-MM-DD format.

### Use cases

- Checking whether a state or national park campground has open campsites for specific travel dates.
- Identifying seasonal or emergency closures across public campgrounds over a multi-week window.
- Displaying a daily availability calendar for public campgrounds discovered through search.
- Verifying available site counts before directing users to external government reservation portals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hipcamp/public-campground-availability" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"campground_id": "125", "end_date": "2027-07-14", "start_date": "2027-07-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `campground_id` | string | Yes | Numeric public campground id (autocomplete type campground_public). Pattern: ^[0-9]{1,12}$. |
| `end_date` | string | Yes | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `start_date` | string | Yes | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "campground_id": "125",
  "count": 14,
  "days": [
    {
      "campsites_count": 0,
      "date": "2027-07-01",
      "status": "CLOSED"
    }
  ],
  "end_date": "2027-07-14",
  "is_available": false,
  "is_restricted_available": false,
  "observed_at_ms": 1798476574893,
  "start_date": "2027-07-01",
  "total_available_campsites_count": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `campground_id` | The numeric identifier of the queried public campground. |
| `count` | The total number of calendar days included in the availability response. |
| `days[].date` | The specific calendar date for the status entry, formatted as YYYY-MM-DD in the campground's local time. |
| `days[].status` | The operational and booking status for the day, such as AVAILABLE, CLOSED, or UNKNOWN. |
| `days[].campsites_count` | The number of bookable campsites available on that date. |
| `is_available` | A boolean indicating if at least one campsite is available within the queried date range. |
| `total_available_campsites_count` | The total count of available campsite-nights summed across all requested dates. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the availability data was captured. |

### Notes

- Obtain the numeric `campground_id` using [hipcamp/autocomplete](autocomplete.md) by looking for results of type `campground_public`.
- Dates passed to `start_date` and `end_date` must strictly match the `YYYY-MM-DD` pattern and represent the campground's local timezone.
- This endpoint does not return pricing information, and dates often report an `UNKNOWN` status depending on external reporting.
- Data comes from Hipcamp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hipcamp/public-campground-availability.json`](../../../catalog/models/hipcamp/public-campground-availability.json) · Store page: https://www.sandbase.ai/model/hipcamp/public-campground-availability
