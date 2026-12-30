# Turo Vehicle API: pricing, parameters and code examples

`turo/vehicle` · data API · Turo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/turo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=turo%2Fvehicle#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read one public US Turo vehicle URL: identity, listing status, location, specifications, rating and indicative daily price.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=turo%2Fvehicle#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=turo%2Fvehicle#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "turo/vehicle", "url": "https://turo.com/us/en/car-rental/united-states/los-angeles-ca/mini/hardtop-4-door/3810588"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('turo/vehicle', {'url': 'https://turo.com/us/en/car-rental/united-states/los-angeles-ca/mini/hardtop-4-door/3810588'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("turo/vehicle", {
  "url": "https://turo.com/us/en/car-rental/united-states/los-angeles-ca/mini/hardtop-4-door/3810588"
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
	result, err := c.Run(ctx, "turo/vehicle", sandbase.Params{
		"url": "https://turo.com/us/en/car-rental/united-states/los-angeles-ca/mini/hardtop-4-door/3810588",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/turo/vehicle` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end` | string |  | Local wall-clock time at pickup; no UTC offset. Supply start and end together. Pattern: ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$.  |
| `url` | string | yes | A US vehicle URL returned by search. Query strings and fragments are ignored. Pattern: ^https://turo\.com/us/en/[^/]+-rental/united-states/[^/]+/[^/]+/[^/]+/[1-9][0-9]*(?:[?#].*)?$.  |
| `start` | string |  | Local wall-clock time at pickup; no UTC offset. Supply start and end together. Pattern: ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$.  |
| `driver_age` | number |  | Age used for the anonymous estimate; default 30. Prices may depend on age.  |
| `include_quote` | boolean |  | When start/end are omitted, request an estimate for a three-day trip starting 21 days ahead at 10:00 pickup-local time. Explicit dates always request an estimate.  |

## Details

This API retrieves vehicle details, listing status, specifications, and indicative daily pricing for a public US Turo vehicle URL. It requires a valid listing URL and optionally accepts trip start and end dates or a quote flag to generate an estimated rental quote based on driver age.

### Use cases

- Verify vehicle availability status and listing details for a specific Turo car URL.
- Retrieve vehicle specifications including seats, doors, fuel economy, and transmission type.
- Monitor indicative daily rates and user ratings across specific vehicle listings over time.
- Calculate an estimated trip quote for a given driver age over specific start and end times.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/turo/vehicle" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://turo.com/us/en/car-rental/united-states/los-angeles-ca/mini/hardtop-4-door/3810588"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `driver_age` | number | No | Age used for the anonymous estimate; default 30. Prices may depend on age. |
| `end` | string | No | Local wall-clock time at pickup; no UTC offset. Supply start and end together. Pattern: ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$. |
| `include_quote` | boolean | No | When start/end are omitted, request an estimate for a three-day trip starting 21 days ahead at 10:00 pickup-local time. Explicit dates always request an estimate. |
| `start` | string | No | Local wall-clock time at pickup; no UTC offset. Supply start and end together. Pattern: ^\d{4}-\d{2}-\d{2}T\d{2}:\d{2}$. |
| `url` | string | Yes | A US vehicle URL returned by search. Query strings and fragments are ignored. Pattern: ^https://turo\.com/us/en/[^/]+-rental/united-states/[^/]+/[^/]+/[^/]+/[1-9][0-9]*(?:[?#].*)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": null,
  "id": 3810588,
  "indicative_daily_price": {
    "amount": 44.8,
    "currency": "USD"
  },
  "listing_enabled": true,
  "location": {
    "city": "Los Angeles",
    "country": "US",
    "state": "CA",
    "time_zone": "America/Los_Angeles"
  },
  "make": "MINI",
  "model": "Hardtop 4 Door",
  "observed_at_ms": 1798441717440,
  "pricing_query": null,
  "quote": null,
  "rating": 4.95,
  "source_url": "https://turo.com/us/en/car-rental/united-states/los-angeles-ca/mini/hardtop-4-door/3810588",
  "specifications": {
    "automatic_transmission": true,
    "doors": 4,
    "fuel_economy": "34 MPG",
    "fuel_type": "Gas",
    "seats": 5
  },
  "status": "ACTIVE",
  "trim": "Base",
  "trip_count": 25,
  "type": "CAR",
  "url": "https://turo.com/us/en/car-rental/united-states/los-angeles-ca/mini/hardtop-4-door/3810588",
  "year": 2015
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the Turo vehicle listing. |
| `indicative_daily_price.amount` | Estimated base daily rental price as a floating-point number. |
| `indicative_daily_price.currency` | Three-letter ISO currency code for the indicative daily price, such as USD. |
| `listing_enabled` | Boolean flag indicating whether the vehicle listing is currently enabled. |
| `location.time_zone` | IANA time zone string for the vehicle's pickup location. |
| `rating` | Overall customer review score for the vehicle, on a scale up to 5.0. |
| `specifications.automatic_transmission` | Boolean indicating whether the vehicle has an automatic transmission. |
| `specifications.fuel_economy` | Estimated fuel economy represented as a string, including units like MPG. |
| `status` | Current listing status string, such as ACTIVE. |
| `trip_count` | Total number of completed rental trips recorded for this vehicle. |

### Notes

- URLs can be discovered using [turo/search](search.md).
- The start and end fields must be provided together as local wall-clock timestamps in YYYY-MM-DDTHH:mm format without UTC offsets.
- If start and end are omitted, setting include_quote to true estimates a 3-day trip starting 21 days in the future at 10:00 local time; otherwise, quote remains null.
- Rental estimates are not guaranteed checkout totals and may exclude local taxes, protection plans, and additional trip fees.
- Data comes from Turo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/turo/vehicle.json`](../../../catalog/models/turo/vehicle.json) · Store page: https://www.sandbase.ai/model/turo/vehicle
