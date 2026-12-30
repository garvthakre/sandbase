# Hipcamp Land Calendar API: pricing, parameters and code examples

`hipcamp/land-calendar` · data API · Hipcamp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hipcamp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hipcamp%2Fland-calendar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Calendar view of what is already booked or closed for a land or a single site.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fland-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fland-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hipcamp/land-calendar", "masked_id": "v1qhzdl7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hipcamp/land-calendar', {'masked_id': 'v1qhzdl7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hipcamp/land-calendar", {
  "masked_id": "v1qhzdl7"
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
	result, err := c.Run(ctx, "hipcamp/land-calendar", sandbase.Params{
		"masked_id": "v1qhzdl7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hipcamp/land-calendar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `site_id` | string |  | Numeric site id from land or land_sites; when given, the per-site calendar is returned. Pattern: ^[0-9]{1,12}$.  |
| `masked_id` | string | yes | Hipcamp land maskedId, the 8-character token at the end of a land URL (…-v1qhzdl7). Pattern: ^[a-z0-9]{6,12}$.  |

## Details

The Hipcamp Land Calendar API returns unavailable and blocked dates for an entire land parcel or an individual campsite, along with arrival and departure restrictions. It requires a land's unique `masked_id` and can optionally take a numeric `site_id` to scope availability to a specific pitch. Note that it only reports blocked days, so absence from this list does not guarantee booking availability.

### Use cases

- Displaying unavailable dates on a custom booking calendar for a Hipcamp property.
- Checking arrival and departure blackout rules before prompting users for check-in dates.
- Tracking reservation density and site occupancy across a land parcel over time.
- Filtering out known booked dates prior to running detailed site availability checks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hipcamp/land-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"masked_id": "v1qhzdl7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `masked_id` | string | Yes | Hipcamp land maskedId, the 8-character token at the end of a land URL (…-v1qhzdl7). Pattern: ^[a-z0-9]{6,12}$. |
| `site_id` | string | No | Numeric site id from land or land_sites; when given, the per-site calendar is returned. Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "masked_id": "v1qhzdl7",
  "observed_at_ms": 1798473165503,
  "reserved_days": [
    {
      "blocked_for_booking": null,
      "campsite_ids": [
        "1067966"
      ],
      "closed_to_arrival": false,
      "closed_to_departure": false,
      "date": "2027-05-21"
    }
  ],
  "site_id": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of blocked day records returned in the response. |
| `masked_id` | The Hipcamp land identifier queried, matching the URL token. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the calendar snapshot was recorded. |
| `site_id` | The numeric ID of the specific campsite queried, or null if the query covered the entire land. |
| `reserved_days[].date` | The blocked calendar date formatted as YYYY-MM-DD. |
| `reserved_days[].campsite_ids[]` | Array of string campsite identifiers that are reserved or unavailable on this date. |
| `reserved_days[].blocked_for_booking` | Boolean indicating if the specific site is blocked for booking when querying with a site_id, otherwise null. |
| `reserved_days[].closed_to_arrival` | Boolean indicating whether check-ins are disallowed on this date. |
| `reserved_days[].closed_to_departure` | Boolean indicating whether check-outs are disallowed on this date. |

### Notes

- The `masked_id` must match the alphanumeric token at the end of a land URL (`^[a-z0-9]{6,12}$`), while `site_id` must be an integer string up to 12 digits.
- Dates not listed in `reserved_days` are not guaranteed to be bookable; use [hipcamp/land-sites](land-sites.md) to confirm dated availability for specific campsites.
- You can retrieve valid land identifiers using [hipcamp/search-lands](search-lands.md) or [hipcamp/land](land.md).
- Data comes from Hipcamp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hipcamp/land-calendar.json`](../../../catalog/models/hipcamp/land-calendar.json) · Store page: https://www.sandbase.ai/model/hipcamp/land-calendar
