# SynXis booking engine (be.synxis.com) Get Lead Rates API: pricing, parameters and code examples

`be-synxis/get-lead-rates` · data API · SynXis booking engine (be.synxis.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/synxis-booking-engine-be-synxis-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=be-synxis%2Fget-lead-rates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare a chain's hotels for one stay before fetching full availability for one of them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=be-synxis%2Fget-lead-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=be-synxis%2Fget-lead-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "be-synxis/get-lead-rates", "arrive": "2027-03-10", "chain_id": "5154", "depart": "2027-03-12", "hotel_ids": ["45755"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('be-synxis/get-lead-rates', {'arrive': '2027-03-10', 'chain_id': '5154', 'depart': '2027-03-12', 'hotel_ids': ['45755']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("be-synxis/get-lead-rates", {
  "arrive": "2027-03-10",
  "chain_id": "5154",
  "depart": "2027-03-12",
  "hotel_ids": [
    "45755"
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
	result, err := c.Run(ctx, "be-synxis/get-lead-rates", sandbase.Params{
		"arrive": "2027-03-10",
		"chain_id": "5154",
		"depart": "2027-03-12",
		"hotel_ids": []any{"45755"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/be-synxis/get-lead-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rooms` | number |  | Rooms.  |
| `adults` | number |  | Adults.  |
| `arrive` | string | yes | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `depart` | string | yes | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `chain_id` | string | yes | Pattern: ^[0-9]{1,8}$.  |
| `children` | number |  | Children.  |
| `currency` | string |  | Pattern: ^[A-Z]{3}$.  |
| `hotel_ids` | array | yes | Hotel ids.  |

## Details

This API returns the lead room rates (minimum, maximum, and average) for up to 10 hotels within a single chain for a given stay. It requires a chain ID, check-in and check-out dates, and an array of hotel IDs, with optional parameters for guests, rooms, and currency. When a hotel has no inventory available, the response details the specific restriction reasons preventing booking.

### Use cases

- Compare starting stay prices across multiple hotels in the same brand before selecting one.
- Determine whether an unavailable property is blocked by minimum stay rules or sold-out dates.
- Generate prefilled SynXis booking engine URLs for direct checkout links.
- Identify which rate and room codes produce the lowest public price for a property.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/be-synxis/get-lead-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"arrive": "2027-03-10", "chain_id": "5154", "depart": "2027-03-12", "hotel_ids": ["45755"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adults` | number | No | Adults. |
| `arrive` | string | Yes | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `chain_id` | string | Yes | Pattern: ^[0-9]{1,8}$. |
| `children` | number | No | Children. |
| `currency` | string | No | Pattern: ^[A-Z]{3}$. |
| `depart` | string | Yes | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `hotel_ids` | array<string> | Yes | Hotel ids. |
| `rooms` | number | No | Rooms. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adults": 2,
  "arrive": "2027-03-10",
  "chain_id": "5154",
  "children": 0,
  "currency": "USD",
  "depart": "2027-03-12",
  "hotels": [
    {
      "available": true,
      "booking_url": "https://be.synxis.com/?chain=5154&hotel=45755&level=hotel&locale=en-US&arrive=2027-03-10&depart=2027-03-12&adult=2&child=0&rooms=1&currency=USD",
      "failures": [
        {
          "cause": "NoAvailableInventory",
          "percentage": 12
        }
      ],
      "hotel_id": "45755",
      "least_restrictive_failure": null,
      "minimum_inventory": 45,
      "prices": [
        {
          "amount": 2848,
          "amount_with_taxes_fees": 3252.94,
          "currency": "USD",
          "fees_amount": null,
          "rate_code": "DRIFTDINE",
          "room_code": "PEET",
          "tax_amount": 404.94,
          "type": "Maximum"
        }
      ]
    }
  ],
  "nights": 2,
  "observed_at_ms": 1798442847895,
  "rooms": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hotels[].available` | Whether the hotel has at least one bookable room for the requested dates and occupancy. |
| `hotels[].booking_url` | Direct URL to the SynXis booking engine preloaded with the query parameters. |
| `hotels[].failures[].cause` | Restriction code indicating why inventory was unavailable, such as NoAvailableInventory or MaxStayThrough. |
| `hotels[].failures[].percentage` | Percentage of evaluated inventory or rate combinations blocked by this restriction cause. |
| `hotels[].minimum_inventory` | The lowest number of available rooms recorded on any single night of the stay. |
| `hotels[].prices[].type` | Category of the price record, with values such as Minimum, Maximum, or Average. |
| `hotels[].prices[].amount` | Total base room cost for the stay before taxes and fees, in the specified currency. |
| `hotels[].prices[].amount_with_taxes_fees` | Total stay cost inclusive of all estimated taxes and fees. |
| `hotels[].prices[].rate_code` | Alphanumeric code for the rate plan tied to the minimum or maximum price. |
| `hotels[].prices[].room_code` | Alphanumeric code for the room type tied to the minimum or maximum price. |

### Notes

- Dates in `arrive` and `depart` must strictly match the `YYYY-MM-DD` format.
- The `hotel_ids` parameter accepts up to 10 property IDs belonging to the provided `chain_id`.
- You can find valid property IDs for a given chain using [be-synxis/list-chain-hotels](list-chain-hotels.md).
- Once a property is selected, use [be-synxis/get-availability](get-availability.md) to view all available rooms and packages.
- Data comes from SynXis booking engine (be.synxis.com) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/be-synxis/get-lead-rates.json`](../../../catalog/models/be-synxis/get-lead-rates.json) · Store page: https://www.sandbase.ai/model/be-synxis/get-lead-rates
