# Sam's Club API: pricing, parameters and code examples

`samsclub/club` · data API · Sam's Club · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sam-s-club.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=samsclub%2Fclub#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details and hours of one club by its number (the `club_id` in `product.location` or a `/club/<id>` URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=samsclub%2Fclub#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=samsclub%2Fclub#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "samsclub/club", "club_id": "6372"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('samsclub/club', {'club_id': '6372'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("samsclub/club", {
  "club_id": "6372"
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
	result, err := c.Run(ctx, "samsclub/club", sandbase.Params{
		"club_id": "6372",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/samsclub/club` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A `https://www.samsclub.com/club/<clubId>` URL.  |
| `club_id` | string |  | Club number, e.g. `6372`. Pattern: ^[0-9]+$.  |
| `include_services` | boolean |  | Include the in-club services list with hours.  |

## Details

This API retrieves detailed location information for a specific Sam's Club store, including its street address, geographical coordinates, regular hours, and pickup capabilities. It can also return operating schedules and direct contact numbers for internal departments like the pharmacy, cafe, and optical center. To fetch club data, provide either a numeric club identifier or a Sam's Club club URL.

### Use cases

- Displaying club opening hours and department-specific schedules on a local store directory.
- Mapping Sam's Club locations using latitude and longitude coordinates.
- Checking available fulfillment options such as curbside or in-store pickup for a specific club.
- Retrieving contact details and operating times for specific services like the club pharmacy.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/samsclub/club" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"club_id": "6372"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `club_id` | string | No | Club number, e.g. `6372`. Pattern: ^[0-9]+$. |
| `include_services` | boolean | No | Include the in-club services list with hours. |
| `url` | string | No | A `https://www.samsclub.com/club/<clubId>` URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "Dallas",
    "country": "US",
    "line1": "6185 Retail Rd Ste 100",
    "line2": null,
    "postal_code": "75231",
    "state": "TX"
  },
  "capabilities": [
    "PICKUP_INSTORE"
  ],
  "club_id": "6372",
  "display_name": "Dallas, Timber Creek Crossing Sam's Club",
  "hours": [
    {
      "close": "20:00",
      "closed": false,
      "day": "Sunday",
      "open": "09:00"
    }
  ],
  "latitude": 32.862858,
  "longitude": -96.754465,
  "name": "Dallas, Timber Creek Crossing Sam's Club",
  "observed_at_ms": 1798477335069,
  "open_24_hours": false,
  "phone": "214-382-2297",
  "services": [
    {
      "display_name": "Deli",
      "hours": [
        {
          "close": "18:00",
          "closed": false,
          "day": "Sunday",
          "open": "07:00"
        }
      ],
      "name": "DELI",
      "open_24_hours": false,
      "phone": null
    }
  ],
  "source_url": "https://www.samsclub.com/club/6372",
  "temporary_hours": [],
  "type": "SAMS"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `club_id` | The unique numeric identifier for the club location. |
| `address.line1` | The primary street address of the club. |
| `latitude` | The geographic latitude coordinate of the club in decimal degrees. |
| `longitude` | The geographic longitude coordinate of the club in decimal degrees. |
| `capabilities[]` | Supported fulfillment methods and features at this location, such as curbside or in-store pickup. |
| `hours[].day` | The day of the week for the club's general operating schedule. |
| `hours[].open` | The club opening time in 24-hour HH:MM format, or null if closed. |
| `services[].name` | The standardized code name of the specialized in-club service or department, such as PHARMACY or CAFE. |
| `services[].phone` | The direct telephone number for the specific department, or null if unavailable. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the club data was recorded. |

### Notes

- Provide either a numeric `club_id` (matched against pattern `^[0-9]+$`) or a full club webpage `url`.
- The `include_services` boolean parameter controls whether department-specific schedules and contact details are included in the response.
- Club IDs can be retrieved from location data returned by samsclub/product.
- Data comes from Sam's Club and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/samsclub/club.json`](../../../catalog/models/samsclub/club.json) · Store page: https://www.sandbase.ai/model/samsclub/club
