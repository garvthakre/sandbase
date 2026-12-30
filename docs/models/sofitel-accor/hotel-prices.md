# Sofitel Hotels & Resorts (Accor) Hotel Prices API: pricing, parameters and code examples

`sofitel-accor/hotel-prices` · data API · Sofitel Hotels & Resorts (Accor) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sofitel-hotels-resorts-accor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sofitel-accor%2Fhotel-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For a price on given dates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sofitel-accor/hotel-prices", "date_in": "2027-06-15", "date_out": "2027-06-16", "rid": "1295"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sofitel-accor/hotel-prices', {'date_in': '2027-06-15', 'date_out': '2027-06-16', 'rid': '1295'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sofitel-accor/hotel-prices", {
  "date_in": "2027-06-15",
  "date_out": "2027-06-16",
  "rid": "1295"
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
	result, err := c.Run(ctx, "sofitel-accor/hotel-prices", sandbase.Params{
		"date_in": "2027-06-15",
		"date_out": "2027-06-16",
		"rid": "1295",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sofitel-accor/hotel-prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rid` | string | yes | Pattern: ^[A-Za-z0-9]{3,6}$.  |
| `adults` | number |  | Adults.  |
| `locale` | string |  | Language of labels.  |
| `date_in` | string | yes | Check-in date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `currency` | string |  | Pattern: ^[A-Z]{3}$.  |
| `date_out` | string | yes | Check-out date, after date_in. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `room_code` | string |  | Only offers for this room product code (from hotel_rooms), e.g. QEB. Omit for every room. Pattern: ^[A-Za-z0-9]{2,6}$.  |
| `country_market` | string |  | Accor country market slug (as sent by the site for the visitor's country). Pattern: ^[a-z0-9-]+$.  |

## Details

Returns live room rates and booking offers for a specific Sofitel or Accor hotel over a defined stay period. It requires the hotel identifier (`rid`), check-in date (`date_in`), and check-out date (`date_out`), with optional filters for currency, market, and room code. The payload includes total stay costs, member discounts, tax breakdowns, and alternative public prices.

### Use cases

- Checking live room rates and bookable offers for specific stay dates at a selected hotel.
- Comparing Accor member rate discounts against public standard prices for the same room.
- Retrieving itemized tax and fee inclusions for room bookings in a target currency.
- Fetching price quotes filtered to a specific room product code obtained from room inventories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sofitel-accor/hotel-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date_in": "2027-06-15", "date_out": "2027-06-16", "rid": "1295"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adults` | number | No | Adults. |
| `country_market` | string | No | Accor country market slug (as sent by the site for the visitor's country). Pattern: ^[a-z0-9-]+$. |
| `currency` | string | No | Pattern: ^[A-Z]{3}$. |
| `date_in` | string | Yes | Check-in date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_out` | string | Yes | Check-out date, after date_in. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `locale` | string | No | Language of labels. |
| `rid` | string | Yes | Pattern: ^[A-Za-z0-9]{3,6}$. |
| `room_code` | string | No | Only offers for this room product code (from hotel_rooms), e.g. QEB. Omit for every room. Pattern: ^[A-Za-z0-9]{2,6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adults": 1,
  "count": 55,
  "country_market": "united-states-of-america",
  "currency": "USD",
  "date_in": "2027-06-15",
  "date_out": "2027-06-16",
  "observed_at_ms": 1798437963165,
  "offers": [
    {
      "aggregation_type": "TOTAL_STAY",
      "alternative": {
        "bookable": true,
        "categories": [
          "STANDARD"
        ],
        "formatted_amount": "$1,232.35",
        "label": null
      },
      "amount": 1171.36,
      "categories": [
        "MEMBER_RATE"
      ],
      "currency": "USD",
      "deductions": [
        {
          "formatted_amount": "$60.99",
          "percent": 5,
          "type": "MEMBER_RATE"
        }
      ],
      "formatted_amount": "$1,171.36",
      "length_of_stay": {
        "unit": "NIGHT",
        "value": 1
      },
      "quantity": 1,
      "room_code": "QEB",
      "tax_note": "Taxes and fees included.",
      "taxes_excluded_label": null,
      "taxes_included_breakdown": [
        "of which VAT National taxes on accommodation : 10.0% (per night/per product)"
      ],
      "taxes_included_label": "Taxes included : $117.88"
    }
  ],
  "rid": "1295",
  "room_code": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of available room offers returned for the requested stay. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the pricing data was recorded. |
| `offers[].room_code` | The product code identifying the specific room type, such as 'QEB'. |
| `offers[].amount` | The total monetary amount for the stay as a numeric float in the specified currency. |
| `offers[].formatted_amount` | The total stay price formatted as a display string with the currency symbol. |
| `offers[].alternative.formatted_amount` | The formatted total price of the standard public alternative rate when a member rate is applied. |
| `offers[].deductions[].percent` | The discount percentage subtracted from the standard rate to calculate the offer amount. |
| `offers[].tax_note` | Human-readable summary describing whether taxes and service fees are included in the price. |
| `offers[].taxes_included_breakdown[]` | Itemized list of included fees, taxes, and percentage levies applied per night, person, or product. |

### Notes

- Dates must be provided in `YYYY-MM-DD` format with `date_out` set strictly after `date_in`.
- An empty `offers` array indicates no bookable rooms exist for the requested dates, which is a warning condition rather than an error.
- Providing an unrecognized or invalid `rid` returns a `not_found` error status.
- Room codes can be looked up beforehand using [sofitel-accor/hotel-rooms](hotel-rooms.md) to filter pricing for a single room type.
- Data comes from Sofitel Hotels & Resorts (Accor) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sofitel-accor/hotel-prices.json`](../../../catalog/models/sofitel-accor/hotel-prices.json) · Store page: https://www.sandbase.ai/model/sofitel-accor/hotel-prices
