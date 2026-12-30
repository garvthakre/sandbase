# SynXis booking engine (be.synxis.com) Get Availability API: pricing, parameters and code examples

`be-synxis/get-availability` · data API · SynXis booking engine (be.synxis.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/synxis-booking-engine-be-synxis-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=be-synxis%2Fget-availability#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The core question: what can I book at this hotel for these dates and how much does it cost.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=be-synxis%2Fget-availability#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=be-synxis%2Fget-availability#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "be-synxis/get-availability", "url": "https://be.synxis.com/?chain=5154&hotel=45755&level=hotel&locale=en-US&arrive=2027-03-10&depart=2027-03-11&adult=2&child=0&rooms=1&currency=USD"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('be-synxis/get-availability', {'url': 'https://be.synxis.com/?chain=5154&hotel=45755&level=hotel&locale=en-US&arrive=2027-03-10&depart=2027-03-11&adult=2&child=0&rooms=1&currency=USD'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("be-synxis/get-availability", {
  "url": "https://be.synxis.com/?chain=5154&hotel=45755&level=hotel&locale=en-US&arrive=2027-03-10&depart=2027-03-11&adult=2&child=0&rooms=1&currency=USD"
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
	result, err := c.Run(ctx, "be-synxis/get-availability", sandbase.Params{
		"url": "https://be.synxis.com/?chain=5154&hotel=45755&level=hotel&locale=en-US&arrive=2027-03-10&depart=2027-03-11&adult=2&child=0&rooms=1&currency=USD",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/be-synxis/get-availability` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A public booking URL such as https://be.synxis.com/?chain=5154&hotel=45755&arrive=2026-11-10&depart=2026-11-12&adult=2. Its chain, hotel, arrive, depart, adult, child, rooms, currency and locale parameters fill any…  |
| `rooms` | number |  | Rooms.  |
| `adults` | number |  | Adults.  |
| `arrive` | string |  | Arrival date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `depart` | string |  | Departure date, YYYY-MM-DD; must be after `arrive`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `locale` | string |  | Content language, e.g. en-US. Only en-US was verified. Pattern: ^[a-z]{2}-[A-Z]{2}$.  |
| `chain_id` | string |  | Numeric SynXis chain id (5154 Design Hotels, 10237 Preferred Hotels and Resorts). Pattern: ^[0-9]{1,8}$.  |
| `children` | number |  | Children.  |
| `currency` | string |  | ISO 4217 code the prices are quoted in. Pattern: ^[A-Z]{3}$.  |
| `hotel_id` | string |  | Numeric SynXis hotel id (45755 Drift Santa Barbara). Pattern: ^[0-9]{1,8}$.  |
| `child_ages` | array |  | One age per child when the hotel prices by child age; length must equal `children` when given.  |
| `max_products` | number |  | Paging.Size sent to the engine: at most this many room x rate products (sorted rooms then rates). total_products still reports how many the engine priced; coverage is marked partial when it exceeds this.  |

## Details

This API retrieves live room availability, rate plans, and nightly pricing for a specific stay at a SynXis-powered hotel. It returns priced bookable room-and-rate products alongside associated booking policies, cancellation terms, and itemized taxes and fees. Requests require either a direct SynXis booking engine URL or explicit stay parameters including hotel ID, chain ID, arrival date, departure date, and guest counts.

### Use cases

- Checking real-time room inventory and rates for specified check-in and check-out dates.
- Displaying daily and total price breakdowns including local hotel taxes and service fees.
- Verifying booking deposits, guarantee rules, and cancellation fee deadlines before reservation.
- Evaluating why a hotel cannot fulfill a requested stay using the least restrictive failure status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/be-synxis/get-availability" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://be.synxis.com/?chain=5154&hotel=45755&level=hotel&locale=en-US&arrive=2027-03-10&depart=2027-03-11&adult=2&child=0&rooms=1&currency=USD"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adults` | number | No | Adults. |
| `arrive` | string | No | Arrival date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `chain_id` | string | No | Numeric SynXis chain id (5154 Design Hotels, 10237 Preferred Hotels and Resorts). Pattern: ^[0-9]{1,8}$. |
| `child_ages` | array<number> | No | One age per child when the hotel prices by child age; length must equal `children` when given. |
| `children` | number | No | Children. |
| `currency` | string | No | ISO 4217 code the prices are quoted in. Pattern: ^[A-Z]{3}$. |
| `depart` | string | No | Departure date, YYYY-MM-DD; must be after `arrive`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `hotel_id` | string | No | Numeric SynXis hotel id (45755 Drift Santa Barbara). Pattern: ^[0-9]{1,8}$. |
| `locale` | string | No | Content language, e.g. en-US. Only en-US was verified. Pattern: ^[a-z]{2}-[A-Z]{2}$. |
| `max_products` | number | No | Paging.Size sent to the engine: at most this many room x rate products (sorted rooms then rates). total_products still reports how many the engine priced; coverage is marked partial when it exceeds this. |
| `rooms` | number | No | Rooms. |
| `url` | string | No | A public booking URL such as https://be.synxis.com/?chain=5154&hotel=45755&arrive=2026-11-10&depart=2026-11-12&adult=2. Its chain, hotel, arrive, depart, adult, child, rooms, currency and locale parameters fill any input not given explicitly. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adults": 2,
  "arrive": "2027-03-10",
  "booking_policies": [
    {
      "code": "D50",
      "deposit": {
        "amount": 1,
        "due_days": 1,
        "due_type": "NumberDaysAfterBooking",
        "type": "NumberNightsOfStay"
      },
      "description": "Reservations must be guaranteed with a deposit of 1 night fee plus tax 24 hours after the booking. The remaining balance will be charged on the 7th day befor...",
      "guarantee_level": "Deposit",
      "refundable_stay": "Refundable"
    }
  ],
  "booking_url": "https://be.synxis.com/?chain=5154&hotel=45755&level=hotel&locale=en-US&arrive=2027-03-10&depart=2027-03-11&adult=2&child=0&rooms=1&currency=USD",
  "cancel_policies": [
    {
      "cancel_fee_type": "PercentAmountOfStay",
      "cancel_fee_value": 100,
      "cancel_time_in": 7,
      "charge_type": "ChargeWithinDays",
      "code": "C7",
      "description": "Reservations must be cancelled or modified 7 days prior to arrival day to avoid a full stay fee including tax. No-Show fee: Full stay including tax. Reservat...",
      "no_show_fee_type": "% of amt of stay",
      "no_show_fee_value": 100
    }
  ],
  "chain_id": "5154",
  "charges": [
    {
      "amount": 0.195,
      "charge_per": "FlatCharge",
      "code": "STT",
      "description": "0.195% State Tourism Tax will be added per room per night on the rate displayed",
      "factor_type": "Percentage",
      "frequency": "PerNight",
      "is_inclusive": false,
      "level": "Hotel",
      "name": "State Tourism Tax",
      "type": "StateTax"
    }
  ],
  "children": 0,
  "currency": "USD",
  "depart": "2027-03-11",
  "hotel_id": "45755",
  "least_restrictive_failure": {
    "additional_information": "2",
    "date": "2027-03-10",
    "level": "ProductControl",
    "status": "MinStayArrive"
  },
  "locale": "en-US",
  "nights": 1,
  "observed_at_ms": 1798442876224,
  "products": [
    {
      "available": true,
      "available_inventory": 26,
      "booking_policy_code": "D50",
      "cancel_policy_code": "C7",
      "daily": [
        {
          "amount": 419,
          "amount_with_taxes_fees": 478.58,
          "available_inventory": 26,
          "date": "2027-03-10",
          "fees_amount": 0,
          "tax_amount": 59.58
        }
      ],
      "is_maximum_priced": false,
      "is_minimum_priced": false,
      "per_night": {
        "amount": 419,
        "amount_payable_now": null,
        "amount_with_taxes_fees": 478.58,
        "currency": "USD",
        "fees_amount": 0,
        "tax_amount": 59.58
      },
      "product_id": "6ec1b5e4-fded-44b6-b72a-28e325a17610",
      "rate_code": "BAR",
      "room_code": "CITY",
      "taxes_fees_included": false,
      "total": {
        "amount": 419,
        "amount_payable_now": 478.58,
        "amount_with_taxes_fees": 478.58,
        "currency": "USD",
        "fees_amount": 0,
        "tax_amount": 59.58
      }
    }
  ],
  "rate_plans": [
    {
      "category_code": "RETAIL",
      "code": "BAR",
      "currency": "USD",
      "description": "Our standard nightly rate, with no special offers or promotions applied. Cannot be combined with other offers.",
      "detailed_description": "Our standard nightly rate, with no special offers or promotions applied. Cannot be combined with other offers.",
      "display_name": "Base Rate",
      "name": "Base Rate",
      "rate_class": "Rack"
    }
  ],
  "result": "Success",
  "room_types": [
    {
      "bedding": "1 x Queen",
      "category_code": "ROOMS",
      "code": "CITY",
      "description": "Well-equipped, and comfortable — perfect for solo travelers or an intimate retreat for two.<br><br>",
      "detailed_description": "Located in the heart of downtown on lively State Street, Cozy rooms (141–195 sq. ft.) offer an intimate retreat with a queen-sized bed, streaming TV, free Wi...",
      "features": [
        "Telephone"
      ],
      "guest_limit": 2,
      "images": [
        "https://controlcenter-p1.synxis.com/hotel/45755/Images/Room/city-view-cozy-be-01.jpg"
      ],
      "name": "Cozy",
      "room_class": "Deluxe",
      "size": {
        "max": 195,
        "min": 141,
        "units": "SquareFeet"
      },
      "views": []
    }
  ],
  "rooms": 1,
  "total_products": 32
}
```

### Response fields

| Field | Meaning |
|---|---|
| `result` | Indicates whether priced products were returned ('Success') or if the hotel has no inventory for the stay ('Failure'). |
| `least_restrictive_failure` | Details the primary constraint preventing booking when result is Failure, such as minimum stay arrival requirements. |
| `products[].product_id` | A unique UUID identifier for the specific room and rate plan combination. |
| `products[].daily[].amount_with_taxes_fees` | The total cost for a specific night including both room charges and all applicable taxes and fees. |
| `products[].total.amount_payable_now` | The portion of the total cost due at the time of booking in the specified currency. |
| `charges[].amount` | The numeric rate of the tax or fee, interpreted as a percentage or flat fee according to factor_type. |
| `booking_policies[].deposit.due_type` | The condition determining when the deposit payment must be received, such as NumberDaysAfterBooking. |
| `cancel_policies[].cancel_time_in` | The number of days prior to arrival by which a reservation must be cancelled to avoid penalties. |
| `room_types[].size.units` | The measurement unit used for the room dimensions, such as SquareFeet. |

### Notes

- Dates for arrive and depart must follow the YYYY-MM-DD format, with depart set after arrive.
- Passing a valid booking engine `url` automatically populates omitted parameters including chain_id, hotel_id, dates, guest counts, currency, and locale.
- If you only need baseline calendar prices across a range of dates instead of full stay quotes, use [be-synxis/get-lead-rates](get-lead-rates.md).
- Product lists can be capped using `max_products`, but coverage is flagged as partial if total priced options exceed this limit.
- Data comes from SynXis booking engine (be.synxis.com) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/be-synxis/get-availability.json`](../../../catalog/models/be-synxis/get-availability.json) · Store page: https://www.sandbase.ai/model/be-synxis/get-availability
