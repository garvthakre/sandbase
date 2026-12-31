# Auction.com Property Valuation API: pricing, parameters and code examples

`auction/get-valuation` · data API · Auction.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auction-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=auction%2Fget-valuation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pricing context for a listing (AVM, comps, last sale prices, assessed and tax values).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=auction%2Fget-valuation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=auction%2Fget-valuation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "auction/get-valuation", "listing_id": "2204557"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('auction/get-valuation', {'listing_id': '2204557'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("auction/get-valuation", {
  "listing_id": "2204557"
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
	result, err := c.Run(ctx, "auction/get-valuation", sandbase.Params{
		"listing_id": "2204557",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/auction/get-valuation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An auction.com /details/{slug}-{listing_id} URL.  |
| `listing_id` | string |  | Pattern: ^[0-9]{1,12}$.  |

## Details

This endpoint returns property valuation estimates, local comparable sales, neighborhood pricing trends, tax assessments, and recorded transaction history for a specific Auction.com listing. Requests require either a numeric listing identifier or a valid Auction.com listing detail URL.

### Use cases

- Evaluate an automated composite valuation and expected rental range before bidding on a foreclosure property.
- Review recent comparable sales within a fraction of a mile to verify local market value.
- Analyze historical sales and listing records to assess previous transaction amounts and price changes.
- Check official county tax assessments alongside land and improvement value breakdowns.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/auction/get-valuation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "2204557"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | string | No | Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | An auction.com /details/{slug}-{listing_id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "comparables": [
    {
      "address": "280 W FORREST ST",
      "bathrooms": 4,
      "bedrooms": 6,
      "coordinates": {
        "lat": 33.42018,
        "lon": -82.31614
      },
      "distance_miles": 0.1,
      "land_area_sqft": 30013,
      "living_area_sqft": 2936,
      "rent_date": null,
      "rent_price": null,
      "sold_date": "2025-08-27T00:00:00.000Z",
      "sold_price": 350000,
      "source": "MLS",
      "type": "sold",
      "year_built": 1950
    }
  ],
  "country": "US",
  "currency": "USD",
  "estimates": [
    {
      "estimated": 2152,
      "high": 2772,
      "low": 1532,
      "type": "rental"
    }
  ],
  "listing_id": "2204557",
  "neighborhood": {
    "location": "30814",
    "median_age": 21,
    "median_sold_price": 319900,
    "owner_occupancy_ratio": 0.7889,
    "price_range": {
      "high": 469000,
      "low": 45000
    },
    "rental_occupancy_ratio": 0.2111,
    "rental_range": {
      "high": 2772,
      "low": 1532
    },
    "value_trend": -0.004
  },
  "observed_at_ms": 1798477305587,
  "property_report_hidden": false,
  "rental_estimate_hidden": false,
  "tax_assessment": {
    "assessed_value": 287837,
    "assessed_year": 2026,
    "improvement_value": 242327,
    "land_value": 45510,
    "tax_value": 3320,
    "tax_year": 2026
  },
  "transactions": [
    {
      "amount": 350000,
      "date": "2026-05-15",
      "source": "MLS",
      "type": "list"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `estimates[].type` | The classification of the valuation estimate, such as rental or composite. |
| `estimates[].estimated` | The calculated benchmark value or monthly rent in the listing currency (USD). |
| `comparables[].distance_miles` | The geographic distance between the subject property and the comparable sale in miles. |
| `comparables[].sold_price` | The final recorded sale price of the comparable property in USD. |
| `neighborhood.median_sold_price` | The median sale price for homes in the listing's local postal area or market segment. |
| `neighborhood.owner_occupancy_ratio` | The proportion of housing units in the neighborhood occupied by homeowners, represented as a decimal between 0 and 1. |
| `tax_assessment.assessed_value` | The total assessed property value for taxation purposes for the recorded tax year. |
| `transactions[].type` | The transaction event type for the property, such as list or sold. |

### Notes

- Provide either a numeric `listing_id` (1 to 12 digits) or a full Auction.com detail `url` matching `/details/{slug}-{listing_id}`.
- Comparables include geographic coordinates, MLS or public record sources, and physical characteristics such as living area and year built.
- Combine this valuation data with property details and bidding information using [auction/get-listing](get-listing.md).
- Data comes from Auction.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/auction/get-valuation.json`](../../../catalog/models/auction/get-valuation.json) · Store page: https://www.sandbase.ai/model/auction/get-valuation
