# GolfNow US Tee Time Rates API: pricing, parameters and code examples

`golfnow/tee-time-rates` · data API · GolfNow US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/golfnow-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=golfnow%2Ftee-time-rates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Expand `has_more_rates` on a `facility_tee_times` row.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Ftee-time-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=golfnow%2Ftee-time-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "golfnow/tee-time-rates", "facility_id": 877}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('golfnow/tee-time-rates', {'facility_id': 877})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("golfnow/tee-time-rates", {
  "facility_id": 877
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
	result, err := c.Run(ctx, "golfnow/tee-time-rates", sandbase.Params{
		"facility_id": 877,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/golfnow/tee-time-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Play date used when `tee_time_id` is omitted, `YYYY-MM-DD` (default tomorrow, UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `players` | number |  | Players to price for, 1-4 (default 2).  |
| `facility_id` | number | yes | Facility id.  |
| `tee_time_id` | number |  | `tee_time_id` from `facility_tee_times` (may be negative). Omit to use the day's first tee time.  |

## Details

This API returns the full list of available pricing tiers and booking variants—such as resident status, 9- or 18-hole options, and cart inclusions—for a single tee time. It requires a facility identifier and optionally accepts a specific tee time identifier, play date, and player count. If no tee time is specified, it returns rate options for the earliest tee time on the given date.

### Use cases

- Expanding full pricing details when a tee time listing indicates additional rates are available.
- Comparing resident versus non-resident rates and discounts for a group booking.
- Checking whether a cart is included or charged separately for 9-hole and 18-hole options.
- Auditing fee breakdowns including greens fees, taxes, and transaction charges per player.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/golfnow/tee-time-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"facility_id": 877}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Play date used when `tee_time_id` is omitted, `YYYY-MM-DD` (default tomorrow, UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `facility_id` | number | Yes | Facility id. |
| `players` | number | No | Players to price for, 1-4 (default 2). |
| `tee_time_id` | number | No | `tee_time_id` from `facility_tee_times` (may be negative). Omit to use the day's first tee time. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "country": "US",
  "facility_id": 877,
  "facility_name": "Dubsdread Golf Course",
  "group_size_limit": 6,
  "holes": 0,
  "is_pay_now": false,
  "is_rate_restricted": false,
  "is_reservation_restricted": false,
  "local_time": "2026-12-29T08:40:00",
  "observed_at_ms": 1798478271250,
  "player_rule": "OneTwo",
  "players": 2,
  "rates": [
    {
      "cart_included": true,
      "currency": "USD",
      "detail_url": null,
      "due_at_course": 0,
      "due_online": 0,
      "greens_fee": 60,
      "holes": 18,
      "is_hot_deal": false,
      "name": "Resident",
      "percent_discount": 12,
      "player_rule": "OneTwo",
      "rate_id": -1058706728,
      "rate_set_type": "Course",
      "regular_price": 68,
      "sales_tax": 0,
      "tags": [
        "18"
      ],
      "taxes_and_fees": 0,
      "transaction_fees": 2.99,
      "transportation": "Cart Included"
    }
  ],
  "source": "golfnow.com",
  "tee_time_id": -1058706728,
  "url": "https://www.golfnow.com/tee-times/facility/877/tee-time/-1058706728"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `facility_id` | Unique numeric identifier for the golf facility. |
| `local_time` | Local start date and time of the round formatted as an ISO 8601 string. |
| `rates[].name` | Title of the rate variant, such as Resident or Non Resident. |
| `rates[].holes` | Number of holes included in the rate option, typically 9 or 18. |
| `rates[].greens_fee` | Base greens fee charged per player in the listed currency. |
| `rates[].cart_included` | Boolean indicating whether riding cart rental is bundled into the rate. |
| `rates[].transaction_fees` | Per-player transaction processing fee charged in the listed currency. |
| `rates[].percent_discount` | Integer percentage discount applied relative to the rate's regular price. |

### Notes

- The `tee_time_id` value can be negative and matches the IDs provided by [golfnow/facility-tee-times](facility-tee-times.md).
- If `tee_time_id` is omitted, the API returns rates for the first tee time matching `date` (formatted `YYYY-MM-DD`, defaulting to tomorrow UTC).
- The `players` parameter accepts an integer between 1 and 4, defaulting to 2 if not provided.
- All pricing fields inside the `rates` array represent amounts per individual player.
- Data comes from GolfNow US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/golfnow/tee-time-rates.json`](../../../catalog/models/golfnow/tee-time-rates.json) · Store page: https://www.sandbase.ai/model/golfnow/tee-time-rates
