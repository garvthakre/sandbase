# GolfNow US Facility Day Summaries API: pricing, parameters and code examples

`golfnow/facility-day-summaries` · data API · GolfNow US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/golfnow-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=golfnow%2Ffacility-day-summaries#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pick a day before calling `facility_tee_times`; up to 31 days per call.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Ffacility-day-summaries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Ffacility-day-summaries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "golfnow/facility-day-summaries", "facility_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('golfnow/facility-day-summaries', {'facility_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("golfnow/facility-day-summaries", {
  "facility_id": 10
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
	result, err := c.Run(ctx, "golfnow/facility-day-summaries", sandbase.Params{
		"facility_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/golfnow/facility-day-summaries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Last day, `YYYY-MM-DD` (default `from` + 6 days; at most 30 days after `from`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `from` | string |  | First day, `YYYY-MM-DD` (default today, UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `facility_id` | number | yes | Facility id.  |

## Details

The GolfNow US Facility Day Summaries API returns day-by-day availability summaries for a single golf facility over a specified date range. Each response includes tee-time counts, minimum and maximum pricing, and promotional deal flags per date. Requests require a numeric facility ID and optionally accept start and end dates.

### Use cases

- Checking which days have open tee times at a facility before querying specific hourly slots.
- Displaying a monthly booking calendar with low and high price ranges per day.
- Identifying upcoming dates that feature discounted hot deals at a target course.
- Filtering out fully booked dates across a multi-week travel itinerary.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/golfnow/facility-day-summaries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facility_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `facility_id` | number | Yes | Facility id. |
| `from` | string | No | First day, `YYYY-MM-DD` (default today, UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `to` | string | No | Last day, `YYYY-MM-DD` (default `from` + 6 days; at most 30 days after `from`). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 0,
  "country": "US",
  "days": [],
  "facility_id": 10,
  "from": "2026-12-28",
  "observed_at_ms": 1798475832781,
  "source": "golfnow.com",
  "to": "2027-01-03"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of available day summary records returned in the response. |
| `country` | Two-letter country code for the facility location, such as US. |
| `facility_id` | Unique numeric identifier of the golf facility. |
| `from` | Start date for the returned availability window in YYYY-MM-DD format. |
| `to` | End date for the returned availability window in YYYY-MM-DD format. |
| `observed_at_ms` | Timestamp when the facility availability data was observed, in Unix milliseconds. |
| `source` | Domain name identifying the data source. |

### Notes

- The `from` and `to` parameters must be provided in `YYYY-MM-DD` format; if omitted, `from` defaults to current UTC date and `to` defaults to 6 days after `from`.
- The requested date range between `from` and `to` cannot exceed 30 days (up to 31 days inclusive).
- When a facility has no scheduled tee times in the selected window, `days` returns as an empty array and `count` is set to 0.
- Use this endpoint to identify available dates before retrieving specific tee times via [golfnow/facility-tee-times](facility-tee-times.md).
- Data comes from GolfNow US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/golfnow/facility-day-summaries.json`](../../../catalog/models/golfnow/facility-day-summaries.json) · Store page: https://www.sandbase.ai/model/golfnow/facility-day-summaries
