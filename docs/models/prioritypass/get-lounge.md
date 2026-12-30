# Priority Pass lounge directory, Get Lounge API: pricing, parameters and code examples

`prioritypass/get-lounge` · data API · Priority Pass lounge directory, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/priority-pass-lounge-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prioritypass%2Fget-lounge#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full detail for a lounge or restaurant from list_airport_lounges.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Fget-lounge#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Fget-lounge#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prioritypass/get-lounge", "airport_slug": "heathrow", "country_slug": "united-kingdom", "lounge_slug": "lhr33-no-1-lounge-heathrow-t2"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prioritypass/get-lounge', {'airport_slug': 'heathrow', 'country_slug': 'united-kingdom', 'lounge_slug': 'lhr33-no-1-lounge-heathrow-t2'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prioritypass/get-lounge", {
  "airport_slug": "heathrow",
  "country_slug": "united-kingdom",
  "lounge_slug": "lhr33-no-1-lounge-heathrow-t2"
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
	result, err := c.Run(ctx, "prioritypass/get-lounge", sandbase.Params{
		"airport_slug": "heathrow",
		"country_slug": "united-kingdom",
		"lounge_slug": "lhr33-no-1-lounge-heathrow-t2",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prioritypass/get-lounge` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Site locale prefix; default en-GB.  |
| `lounge_slug` | string | yes | Outlet slug (lowercase code plus hyphenated name), e.g. lhr33-no-1-lounge-heathrow-t2. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `airport_slug` | string | yes | Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `country_slug` | string | yes | Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

This API returns detailed profile information for a specific airport lounge or dining outlet, including its current open status, weekly access hours, entry conditions, amenities, terminal location, and user ratings. It requires `country_slug`, `airport_slug`, and `lounge_slug` as path parameters, and accepts an optional `locale`.

### Use cases

- Display full operating hours, photos, and terminal directions on a lounge detail screen.
- Verify real-time open status and entry eligibility before directing travelers to a lounge.
- Present a categorized checklist of included amenities and services that require extra payment.
- Show guest limits, maximum stay duration, and dress code conditions to passengers planning a visit.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prioritypass/get-lounge" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"airport_slug": "heathrow", "country_slug": "united-kingdom", "lounge_slug": "lhr33-no-1-lounge-heathrow-t2"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `airport_slug` | string | Yes | Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `country_slug` | string | Yes | Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `locale` | string | No | Site locale prefix; default en-GB. |
| `lounge_slug` | string | Yes | Outlet slug (lowercase code plus hyphenated name), e.g. lhr33-no-1-lounge-heathrow-t2. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access_hours": [
    {
      "day": "monday",
      "end_time": "21:00",
      "start_time": "05:00"
    }
  ],
  "access_times_description": "05:00 - 21:00 daily",
  "access_types": [
    "WALK_UP"
  ],
  "additional_conditions": [
    "Access is permitted 3 hours prior to scheduled flight departure"
  ],
  "airport_slug": "heathrow",
  "award": null,
  "category": "LOUNGE",
  "conditions": [
    "No smoking (including vaping)"
  ],
  "country_slug": "united-kingdom",
  "facilities": [
    {
      "age_limit": null,
      "available": false,
      "extra_payment_required": false,
      "id": "aLaCarteMenu",
      "name": "A la carte menu"
    }
  ],
  "images": [
    "https://images.ctfassets.net/687qsr16btly/4ypVjNXLjtNoFiUjEmKy6M/a0a3387bcd982b6f8b2a3918eef8c309/IMG_2188.jpeg"
  ],
  "important_information": [
    "Opening times for the following dates:\n25DEC26: 06:00 - 15:00\n31DEC26: 05:00 - 19:00"
  ],
  "locale": "en-GB",
  "location": {
    "airport_code": "LHR",
    "airport_name": "Heathrow",
    "city": "London",
    "country": "United Kingdom",
    "description": "Airside - after passing through Security Checks and Duty Free. Take the lifts adjacent to Gate A18 to the lower Ground Level, to where the lounge is located.",
    "terminal": "Terminal 2"
  },
  "location_details": [
    "Departures"
  ],
  "lounge_code": "LHR33",
  "max_guests": "Unlimited",
  "max_stay_hours": "3",
  "name": "No.1 Lounge",
  "observed_at_ms": 1798473128471,
  "open_status": "OPEN",
  "passenger_types": [
    "INTERNATIONAL"
  ],
  "prebook_available": false,
  "rating": {
    "average": 3.99,
    "count": 3368
  },
  "slug": "lhr33-no-1-lounge-heathrow-t2",
  "status": "ACTIVE",
  "url": "https://www.prioritypass.com/en-GB/lounges/united-kingdom/heathrow/lhr33-no-1-lounge-heathrow-t2"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `access_hours[]` | List of scheduled weekly access windows, each containing the day of the week and start and end times in 24-hour HH:MM format. |
| `open_status` | Current operational state of the lounge, such as OPEN. |
| `facilities[].available` | Boolean flag indicating whether the specific facility or service is currently offered. |
| `facilities[].extra_payment_required` | Boolean or null indicating whether accessing the facility requires an additional fee. |
| `location.description` | Directions and landmarks for locating the lounge once inside the airport terminal. |
| `max_stay_hours` | Maximum permitted stay length per visit as a numeric string. |
| `conditions[]` | List of access rules, dress code requirements, and age admission policies. |
| `rating.average` | Aggregate customer review score represented as a float. |

### Notes

- Slugs must be lowercase alphanumeric strings separated by hyphens matching the pattern ^[a-z0-9]+(-[a-z0-9]+)*$.
- Obtain valid lounge slugs for a specific airport using [prioritypass/list-airport-lounges](list-airport-lounges.md).
- The locale parameter defaults to en-GB if omitted.
- Data comes from Priority Pass lounge directory, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prioritypass/get-lounge.json`](../../../catalog/models/prioritypass/get-lounge.json) · Store page: https://www.sandbase.ai/model/prioritypass/get-lounge
