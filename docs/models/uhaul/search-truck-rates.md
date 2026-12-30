# U-Haul Search Truck Rates API: pricing, parameters and code examples

`uhaul/search-truck-rates` · data API · U-Haul · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-haul.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=uhaul%2Fsearch-truck-rates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The caller wants truck sizes, prices or availability for a move between two places or around one place on a date.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=uhaul%2Fsearch-truck-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=uhaul%2Fsearch-truck-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "uhaul/search-truck-rates", "pickup_location": "Phoenix, AZ"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('uhaul/search-truck-rates', {'pickup_location': 'Phoenix, AZ'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("uhaul/search-truck-rates", {
  "pickup_location": "Phoenix, AZ"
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
	result, err := c.Run(ctx, "uhaul/search-truck-rates", sandbase.Params{
		"pickup_location": "Phoenix, AZ",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/uhaul/search-truck-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pickup_date` | string |  | Pickup date, `YYYY-MM-DD`, from today to about eleven months out. Defaults to 30 days from today when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `pickup_location` | string | yes | `City, ST`, a US zip / Canadian postal code, or a street address, as U-Haul's form accepts.  |
| `dropoff_location` | string |  | Drop-off place for a one-way move. Omit for an in-town rental returned to the pickup location.  |

## Details

This API retrieves rental rates, availability flags, and pricing rules for U-Haul trucks based on a pickup location and date. It supports both in-town rentals returning to the origin and one-way moves with an optional drop-off location. Quotes represent a point-in-time snapshot excluding local taxes and optional insurance coverages.

### Use cases

- Check rental truck model availability and pricing for a local move within a specific city.
- Calculate estimated moving equipment costs including standard mileage and environmental fees.
- Compare rental rates across different truck sizes for a planned move date.
- Price one-way equipment rentals between two distinct geographic locations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/uhaul/search-truck-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"pickup_location": "Phoenix, AZ"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dropoff_location` | string | No | Drop-off place for a one-way move. Omit for an in-town rental returned to the pickup location. |
| `pickup_date` | string | No | Pickup date, `YYYY-MM-DD`, from today to about eleven months out. Defaults to 30 days from today when omitted. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `pickup_location` | string | Yes | `City, ST`, a US zip / Canadian postal code, or a street address, as U-Haul's form accepts. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "add_ons": [
    {
      "code": "KO",
      "description": "Appliance Dolly",
      "rate": 10
    }
  ],
  "allowed_days": null,
  "allowed_distance": null,
  "available_count": 8,
  "currency": "USD",
  "destination": null,
  "distance_unit": "mile",
  "dropoff_location": null,
  "environmental_fee_in_town_per_rental_period": 1,
  "environmental_fee_one_way": 5,
  "expected_arrival_date": null,
  "model_count": 8,
  "models": [
    {
      "availability_text": null,
      "availability_type": 0,
      "best_rate": 19.95,
      "description": "8' Pickup Truck",
      "fees": [
        {
          "amount": 1,
          "description": "Environmental",
          "taxable": null,
          "type_code": 5
        }
      ],
      "has_better_rate": false,
      "hours_available": 0,
      "is_available": true,
      "model_code": "BP",
      "model_type": 1,
      "rate": 19.95,
      "rate_basis": {
        "discount_description": null,
        "distance_unit": "mile",
        "extra_day_rate": 0,
        "extra_mile_rate": 0,
        "has_discount": false,
        "mileage_rate": 0.99,
        "rate_before_discount": 0,
        "rate_type": 0,
        "rental_period_hours": 24,
        "rental_rate": 19.95,
        "weekend_mileage_rate": 1.29
      },
      "savings": 0
    }
  ],
  "observed_at_ms": 1798476611721,
  "origin": {
    "city": "Phoenix",
    "district": "37",
    "mco": "858",
    "region": "AZ"
  },
  "pickup_date": "2027-01-27",
  "pickup_location": "Phoenix, AZ",
  "quote_created_at": "2026-12-28T09:50:10.4877292-07:00",
  "rental_type": "in_town",
  "source_url": "https://www.uhaul.com/Reservations/RatesTrucks/",
  "taxes": "not_stated",
  "use_weekend_mileage_rate": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rental_type` | Indicates whether the quote is an 'in_town' return-to-origin rental or a one-way trip. |
| `currency` | Three-letter currency code for all quoted amounts, determined by the origin market. |
| `models[].description` | Name and nominal size of the truck equipment model. |
| `models[].is_available` | Boolean flag indicating whether the vehicle model is currently available for reservation. |
| `models[].rate` | Base rental fee for the model over the primary rental period. |
| `models[].rate_basis.mileage_rate` | Standard distance charge per unit driven during standard rental hours. |
| `models[].rate_basis.rental_period_hours` | Number of hours included in the base rental rate. |
| `add_ons[].description` | Name of optional accessory equipment such as dollies or furniture pads. |
| `add_ons[].rate` | Rental cost for the corresponding add-on item. |
| `origin.city` | Resolved municipality of the origin rental location. |

### Notes

- `pickup_date` requires a `YYYY-MM-DD` date up to roughly 11 months in advance and defaults to 30 days from today when omitted.
- Omit `dropoff_location` to quote an in-town round-trip move; providing it returns rates and allowances for a one-way move.
- If the pickup address or city name is ambiguous, resolve it first using [uhaul/suggest-locations](suggest-locations.md).
- Data comes from U-Haul and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/uhaul/search-truck-rates.json`](../../../catalog/models/uhaul/search-truck-rates.json) · Store page: https://www.sandbase.ai/model/uhaul/search-truck-rates
