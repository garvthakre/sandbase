# Copart Auction Calendar API: pricing, parameters and code examples

`copart/auction-calendar` · data API · Copart · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/copart.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=copart%2Fauction-calendar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see when a yard sells next or which sales run on a date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=copart%2Fauction-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=copart%2Fauction-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "copart/auction-calendar", "facility_id": 181}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('copart/auction-calendar', {'facility_id': 181})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("copart/auction-calendar", {
  "facility_id": 181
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
	result, err := c.Run(ctx, "copart/auction-calendar", sandbase.Params{
		"facility_id": 181,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/copart/auction-calendar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Exact sale date, YYYY-MM-DD (yard-local). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `state` | string |  | Two-letter state code; matches the sale name prefix (`TX - Dallas South`). Pattern: ^[A-Za-z]{2}$.  |
| `facility_id` | number |  | Yard number (locations.facility_id / lot.yard_number).  |
| `upcoming_only` | boolean |  | Drop sales whose date is before today (UTC).  |

## Details

This API returns scheduled Copart US auction events, including auction IDs, yard numbers, sale dates, start times, time zones, and live status flags. Requests can be filtered by yard facility ID, state code, exact date, or limited to upcoming sales only. If no filters are provided, it returns the full schedule of over 600 sales covering approximately two weeks.

### Use cases

- Find the next scheduled auction date and start time for a specific Copart yard.
- Retrieve all salvage vehicle auctions running across all facilities on a specific date.
- List upcoming live sales within a designated US state.
- Track whether an active auction is currently accepting live bids.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/copart/auction-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facility_id": 181}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Exact sale date, YYYY-MM-DD (yard-local). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `facility_id` | number | No | Yard number (locations.facility_id / lot.yard_number). |
| `state` | string | No | Two-letter state code; matches the sale name prefix (`TX - Dallas South`). Pattern: ^[A-Za-z]{2}$. |
| `upcoming_only` | boolean | No | Drop sales whose date is before today (UTC). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "observed_at_ms": 1798478629297,
  "sales": [
    {
      "auction_date": "2026-12-28",
      "auction_date_ms": 1798444800000,
      "auction_id": 13829983,
      "brand": "COPART",
      "closed_flag": "N",
      "display_time": "12:00 PM CDT",
      "highlights": null,
      "is_live": false,
      "live_bid": false,
      "platform": "Copart US",
      "region": null,
      "sale_name": "TX - Dallas South",
      "sale_type": "2",
      "start_time": "12:00 PM",
      "time_zone": "CDT",
      "virtual_yard": false,
      "yard_number": 181,
      "yards": [
        {
          "name": "TX - Dallas South",
          "number": 181
        }
      ]
    }
  ],
  "todays_auction_date_ms": 1798478629076
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of auction sales returned in the current response. |
| `observed_at_ms` | Unix timestamp in milliseconds when the calendar data was retrieved. |
| `todays_auction_date_ms` | Unix timestamp in milliseconds representing the current auction baseline date. |
| `sales[].auction_id` | Unique integer identifier assigned to the specific scheduled auction sale. |
| `sales[].auction_date` | Local date of the auction formatted as YYYY-MM-DD. |
| `sales[].display_time` | Human-readable start time and time zone abbreviation for the auction. |
| `sales[].is_live` | Boolean indicating whether the auction sale is currently in progress. |
| `sales[].sale_name` | Name of the sale, typically formatted with the two-letter state prefix followed by the yard location. |
| `sales[].yard_number` | Numeric facility identifier corresponding to the hosting Copart yard. |
| `sales[].yards[].number` | Specific yard facility number associated with vehicles included in the sale. |

### Notes

- Dates passed in the `date` parameter must follow the `YYYY-MM-DD` format according to the yard's local time.
- The `state` parameter requires a two-letter postal code (e.g., `TX`) that matches the prefix of the sale name.
- Facility identifiers correspond to the `facility_id` field found in [copart/locations](locations.md) and `yard_number` in [copart/lot](lot.md).
- Data comes from Copart and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/copart/auction-calendar.json`](../../../catalog/models/copart/auction-calendar.json) · Store page: https://www.sandbase.ai/model/copart/auction-calendar
