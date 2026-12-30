# Sofitel Hotels & Resorts (Accor) Hotel Availability Calendar API: pricing, parameters and code examples

`sofitel-accor/hotel-availability-calendar` · data API · Sofitel Hotels & Resorts (Accor) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sofitel-hotels-resorts-accor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sofitel-accor%2Fhotel-availability-calendar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find open dates before calling hotel_prices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel-availability-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel-availability-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sofitel-accor/hotel-availability-calendar", "from": "2027-06-14", "rid": "1295", "to": "2027-06-20"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sofitel-accor/hotel-availability-calendar', {'from': '2027-06-14', 'rid': '1295', 'to': '2027-06-20'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sofitel-accor/hotel-availability-calendar", {
  "from": "2027-06-14",
  "rid": "1295",
  "to": "2027-06-20"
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
	result, err := c.Run(ctx, "sofitel-accor/hotel-availability-calendar", sandbase.Params{
		"from": "2027-06-14",
		"rid": "1295",
		"to": "2027-06-20",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sofitel-accor/hotel-availability-calendar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string | yes | Last day of the window (inclusive), at most 62 days after from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `rid` | string | yes | Pattern: ^[A-Za-z0-9]{3,6}$.  |
| `from` | string | yes | First day of the window, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `adults` | number |  | Adults.  |
| `locale` | string |  | Locale.  |
| `country_market` | string |  | Pattern: ^[a-z0-9-]+$.  |

## Details

This API returns the day-by-day availability status of a specific Sofitel or Accor hotel for a one-night stay across a specified date range. It requires the hotel identifier `rid` alongside `from` and `to` dates, with optional parameters for guests, market, and locale.

### Use cases

- Check whether a hotel has open rooms across a multi-week travel window before requesting rates.
- Render a monthly booking calendar grid showing available and sold-out nights to end users.
- Filter out unavailable dates to minimize unnecessary requests to [sofitel-accor/hotel-prices](hotel-prices.md).
- Monitor date-level room inventory changes for a target property over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sofitel-accor/hotel-availability-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"from": "2027-06-14", "rid": "1295", "to": "2027-06-20"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adults` | number | No | Adults. |
| `country_market` | string | No | Pattern: ^[a-z0-9-]+$. |
| `from` | string | Yes | First day of the window, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `locale` | string | No | Locale. |
| `rid` | string | Yes | Pattern: ^[A-Za-z0-9]{3,6}$. |
| `to` | string | Yes | Last day of the window (inclusive), at most 62 days after from. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adults": 1,
  "count": 7,
  "country_market": "united-states-of-america",
  "days": [
    {
      "date": "2027-06-14",
      "status": "AVAILABLE"
    }
  ],
  "from": "2027-06-14",
  "observed_at_ms": 1798437963432,
  "rid": "1295",
  "to": "2027-06-20"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `adults` | Number of adult guests evaluated for the availability check. |
| `count` | Total number of calendar days included in the queried date window. |
| `country_market` | Slug of the country market used to evaluate inventory and booking rules. |
| `days[].date` | Calendar date for the availability entry in YYYY-MM-DD format. |
| `days[].status` | Room availability indicator for a one-night stay on this date, such as AVAILABLE or UNAVAILABLE. |
| `from` | Start date of the requested calendar window in YYYY-MM-DD format. |
| `observed_at_ms` | Timestamp when the calendar data was observed, expressed in Unix milliseconds. |
| `rid` | Unique 3- to 6-character alphanumeric hotel identifier. |
| `to` | Inclusive end date of the requested calendar window in YYYY-MM-DD format. |

### Notes

- The date window between `from` and `to` cannot exceed 62 days.
- An unknown or invalid `rid` returns a not_found error.
- Once open dates are identified, you can retrieve room rates using [sofitel-accor/hotel-prices](hotel-prices.md).
- Data comes from Sofitel Hotels & Resorts (Accor) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sofitel-accor/hotel-availability-calendar.json`](../../../catalog/models/sofitel-accor/hotel-availability-calendar.json) · Store page: https://www.sandbase.ai/model/sofitel-accor/hotel-availability-calendar
