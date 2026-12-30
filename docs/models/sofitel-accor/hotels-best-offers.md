# Sofitel Hotels & Resorts (Accor) Hotels Best Offers API: pricing, parameters and code examples

`sofitel-accor/hotels-best-offers` · data API · Sofitel Hotels & Resorts (Accor) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sofitel-hotels-resorts-accor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sofitel-accor%2Fhotels-best-offers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To compare several Sofitel hotels for the same dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotels-best-offers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotels-best-offers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sofitel-accor/hotels-best-offers", "date_in": "2027-06-15", "date_out": "2027-06-16", "rids": ["1295", "2783"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sofitel-accor/hotels-best-offers', {'date_in': '2027-06-15', 'date_out': '2027-06-16', 'rids': ['1295', '2783']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sofitel-accor/hotels-best-offers", {
  "date_in": "2027-06-15",
  "date_out": "2027-06-16",
  "rids": [
    "1295",
    "2783"
  ]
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
	result, err := c.Run(ctx, "sofitel-accor/hotels-best-offers", sandbase.Params{
		"date_in": "2027-06-15",
		"date_out": "2027-06-16",
		"rids": []any{"1295", "2783"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sofitel-accor/hotels-best-offers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rids` | array | yes | Rids.  |
| `adults` | number |  | Adults.  |
| `locale` | string |  | Locale.  |
| `date_in` | string | yes | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `currency` | string |  | Pattern: ^[A-Z]{3}$.  |
| `date_out` | string | yes | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `country_market` | string |  | Pattern: ^[a-z0-9-]+$.  |

## Details

Returns the lowest available room offer and availability status across up to 10 Sofitel hotels for a specific stay. The endpoint requires check-in and check-out dates along with an array of hotel identifiers (`rids`), with optional parameters for guest count, currency, country market, and locale. Results include total stay pricing, member discount deductions, public alternative rates, meal plans, and property labels.

### Use cases

- Comparing entry-level room rates across multiple Sofitel hotels in the same city.
- Displaying real-time stay availability and price tags on multi-hotel search result pages.
- Comparing Accor member rates against standard public rates across candidate hotels.
- Filtering multiple hotel options by meal plan inclusions and property feature labels.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sofitel-accor/hotels-best-offers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date_in": "2027-06-15", "date_out": "2027-06-16", "rids": ["1295", "2783"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adults` | number | No | Adults. |
| `country_market` | string | No | Pattern: ^[a-z0-9-]+$. |
| `currency` | string | No | Pattern: ^[A-Z]{3}$. |
| `date_in` | string | Yes | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_out` | string | Yes | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `locale` | string | No | Locale. |
| `rids` | array<string> | Yes | Rids. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adults": 2,
  "count": 2,
  "country_market": "united-states-of-america",
  "currency": "USD",
  "date_in": "2027-06-15",
  "date_out": "2027-06-16",
  "hotels": [
    {
      "availability_reasons": [],
      "availability_status": "AVAILABLE",
      "labels": [
        {
          "code": "BEST_PRICE_GUARANTEE",
          "label": "Best Price Guarantee"
        }
      ],
      "offer": {
        "adults": 2,
        "aggregation_type": "TOTAL_STAY",
        "alternative": {
          "bookable": true,
          "categories": [
            "STANDARD"
          ],
          "formatted_amount": "$1,245",
          "label": null
        },
        "amount": 1183.89,
        "categories": [
          "MEMBER_RATE"
        ],
        "currency": "USD",
        "deductions": [
          {
            "formatted_amount": "$61",
            "percent": 5,
            "type": "MEMBER_RATE"
          }
        ],
        "formatted_amount": "$1,184",
        "length_of_stay": {
          "unit": "NIGHT",
          "value": 1
        },
        "meal_plan": {
          "code": "EUROPEAN_PLAN",
          "label": null
        },
        "tax_note": "Taxes and fees included."
      },
      "rid": "1295"
    }
  ],
  "observed_at_ms": 1798442689432
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hotels[].rid` | Unique property identifier for the hotel. |
| `hotels[].availability_status` | Availability state for the requested stay, such as AVAILABLE or UNAVAILABLE. |
| `hotels[].labels[].code` | Identifier code for a property tag or guarantee, such as BEST_PRICE_GUARANTEE or FAMILY_FRIENDLY. |
| `hotels[].offer.amount` | Total price for the entire stay as a numeric value in the requested currency. |
| `hotels[].offer.formatted_amount` | Display-ready price string for the entire stay including the currency symbol. |
| `hotels[].offer.deductions[].percent` | Discount percentage applied to calculate the member or promotional rate. |
| `hotels[].offer.alternative.formatted_amount` | Display-ready price string for the standard, non-member alternative booking rate. |
| `hotels[].offer.meal_plan.code` | Standard code representing the included dining plan, such as EUROPEAN_PLAN. |

### Notes

- The rids parameter accepts up to 10 hotel IDs in a single request.
- Dates for date_in and date_out must be formatted as YYYY-MM-DD.
- When a hotel cannot accommodate the request, availability_status returns UNAVAILABLE with explanations in availability_reasons, and offer is null.
- To view full room and rate catalogs for an individual property, use [sofitel-accor/hotel-prices](hotel-prices.md).
- Data comes from Sofitel Hotels & Resorts (Accor) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sofitel-accor/hotels-best-offers.json`](../../../catalog/models/sofitel-accor/hotels-best-offers.json) · Store page: https://www.sandbase.ai/model/sofitel-accor/hotels-best-offers
