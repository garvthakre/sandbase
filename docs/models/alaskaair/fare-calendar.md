# Alaska Airlines Fare Calendar API: pricing, parameters and code examples

`alaskaair/fare-calendar` · data API · Alaska Airlines · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alaska-airlines.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alaskaair%2Ffare-calendar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the cheapest days to fly a city pair before running `fare_search` for one date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Ffare-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alaskaair%2Ffare-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alaskaair/fare-calendar", "destination": "LAX", "origin": "SEA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alaskaair/fare-calendar', {'destination': 'LAX', 'origin': 'SEA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alaskaair/fare-calendar", {
  "destination": "LAX",
  "origin": "SEA"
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
	result, err := c.Run(ctx, "alaskaair/fare-calendar", sandbase.Params{
		"destination": "LAX",
		"origin": "SEA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alaskaair/fare-calendar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `adults` | number |  | Adults.  |
| `origin` | string | yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$.  |
| `children` | number |  | Children.  |
| `depart_date` | string |  | Departure date, YYYY-MM-DD. Defaults to 30 days from today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `destination` | string | yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$.  |
| `return_date` | string |  | Set for a round trip; omit or null for one way. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns the lowest trip cash price and award point requirement for departure dates across an approximate 30-day window centered around a target date. It requires 3-letter IATA airport codes for the origin and destination, with optional parameters for passenger counts, departure date, and return date. It allows consumers to scan fare levels across a broad calendar window before requesting specific flight options.

### Use cases

- Identify the cheapest departure days across a month for flexible-date flight searches.
- Graph fare variations and seasonal price shifts for a specific city pair over time.
- Check whether award point redemptions are available across a consecutive range of travel dates.
- Pre-filter candidate travel dates before requesting detailed itinerary options using [alaskaair/fare-search](fare-search.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alaskaair/fare-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"destination": "LAX", "origin": "SEA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adults` | number | No | Adults. |
| `children` | number | No | Children. |
| `depart_date` | string | No | Departure date, YYYY-MM-DD. Defaults to 30 days from today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `destination` | string | Yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$. |
| `origin` | string | Yes | 3-letter IATA station code, e.g. SEA. Pattern: ^[A-Za-z0-9]{3}$. |
| `return_date` | string | No | Set for a round trip; omit or null for one way. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adults": 1,
  "advisories": [],
  "children": 0,
  "count": 31,
  "currency": "USD",
  "dates": [
    {
      "award_points": null,
      "date": "2027-01-12",
      "discounted": false,
      "price_usd": 228.4,
      "solution_id": "SmDI38208QCODqMYPGRCwG002"
    }
  ],
  "depart_date": "2027-01-27",
  "destination": "LAX",
  "observed_at_ms": 1798441201628,
  "origin": "SEA",
  "priced_count": 31,
  "return_date": null,
  "source": "alaskaair.com",
  "trip_type": "one_way",
  "url": "https://www.alaskaair.com/search/api/shoulderDates"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dates[].date` | The departure date evaluated in YYYY-MM-DD format. |
| `dates[].price_usd` | The lowest total price in USD for this date, or null if the date has not been priced. |
| `dates[].award_points` | The minimum loyalty points required for an award ticket on this date, or null if not available. |
| `dates[].discounted` | Boolean indicating whether the price reflects a discounted fare. |
| `dates[].solution_id` | Opaque identifier corresponding to the specific flight solution pricing this date. |
| `count` | Total count of calendar dates included in the response array. |
| `priced_count` | Number of dates in the response that have an active price quote. |
| `trip_type` | Indicates the trip configuration, such as one_way or round trip. |

### Notes

- Airport codes must be 3-letter IATA station codes (e.g., SEA or LAX).
- Dates must use YYYY-MM-DD format; omitting depart_date defaults to 30 days from the current UTC date, and omitting return_date triggers a one-way search.
- Dates that the underlying system has not priced carry a price_usd value of null.
- After identifying an optimal date, use [alaskaair/fare-search](fare-search.md) to retrieve individual flight numbers, times, and seat categories.
- Data comes from Alaska Airlines and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alaskaair/fare-calendar.json`](../../../catalog/models/alaskaair/fare-calendar.json) · Store page: https://www.sandbase.ai/model/alaskaair/fare-calendar
