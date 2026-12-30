# Visor Dealers Get API: pricing, parameters and code examples

`visor/dealers-get` · data API · Visor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/visor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=visor%2Fdealers-get#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Read one dealer by dealer_id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fdealers-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fdealers-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "visor/dealers-get", "dealer_id": "2eae5043-3186-487d-89b8-bcdbdcb7f2ea"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('visor/dealers-get', {'dealer_id': '2eae5043-3186-487d-89b8-bcdbdcb7f2ea'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("visor/dealers-get", {
  "dealer_id": "2eae5043-3186-487d-89b8-bcdbdcb7f2ea"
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
	result, err := c.Run(ctx, "visor/dealers-get", sandbase.Params{
		"dealer_id": "2eae5043-3186-487d-89b8-bcdbdcb7f2ea",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/visor/dealers-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dealer_id` | string | yes | Dealer UUID, the dealer_id field of a dealer or listing result.  |

## Details

This endpoint returns the profile of a single car dealership based on its unique dealer identifier. The response includes address and coordinate data, contact details, sales operating hours, current inventory breakdowns, and specific warranty and return policies.

### Use cases

- Displaying operating hours, phone numbers, and physical address details on a dealership profile page.
- Checking dealer policies such as money-back return windows and limited warranty coverage periods.
- Reviewing total active inventory counts broken down by new, used, and certified vehicles.
- Retrieving dealership geographic coordinates and timezones for proximity filtering and appointment scheduling.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/visor/dealers-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dealer_id": "2eae5043-3186-487d-89b8-bcdbdcb7f2ea"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dealer_id` | string | Yes | Dealer UUID, the dealer_id field of a dealer or listing result. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "address": {
      "city": "Lynnwood",
      "country": "US",
      "line1": "21317 Highway 99",
      "postal_code": "98036",
      "state": "WA"
    },
    "advertises_one_price": true,
    "city": "Lynnwood",
    "country": "US",
    "dealer_group": {
      "dealer_group_id": "dg:carmax",
      "name": "CarMax",
      "website": "https://www.carmax.com"
    },
    "dealer_id": "2eae5043-3186-487d-89b8-bcdbdcb7f2ea",
    "distance_miles": null,
    "fees": {
      "new": null,
      "stated_amount_usd": null,
      "statement": "no_dealer_fees",
      "statement_checked_at": "2026-10-31T23:11:00.100Z",
      "used": null
    },
    "inventory": {
      "certified": 0,
      "new": 0,
      "used": 375
    },
    "latitude": 47.80542,
    "listing_count": 375,
    "longitude": -122.32618,
    "makes": [],
    "name": "CarMax Lynnwood",
    "new_car_add_ons": null,
    "phone": "(425) 697–3206",
    "policies": [
      {
        "applies_to": "used",
        "catches": [
          "Exclusions and limitations apply; confirm written limited warranty copy at store"
        ],
        "checked_on": "2026-12-23",
        "deductible_usd": 0,
        "duration_days": 30,
        "duration_months": null,
        "miles": null,
        "policy_kind": "dealer_warranty",
        "program_name": "CarMax Limited Warranty",
        "quote": "All of our cars are CarMax Certified and come with a 30-day limited warranty. In CT, MN, and RI, it's 60 days/3,000 miles (whichever's first), and in MA, NJ,...",
        "source_url": "https://www.carmax.com/faq/buying-a-car/do-all-carmax-cars-come-with-the-carmax-limited-warranty",
        "summary": "30-day limited warranty nationwide ($0 deductible); 60d/3k in CT/MN/RI and 90d/4k in MA/NJ/NY.",
        "unlimited_miles": true,
        "unlimited_time": false
      }
    ],
    "postal_code": "98036",
    "sales_hours": {
      "friday": {
        "close": "21:00",
        "closed": false,
        "open": "10:00"
      },
      "monday": {
        "close": "21:00",
        "closed": false,
        "open": "10:00"
      },
      "saturday": {
        "close": "21:00",
        "closed": false,
        "open": "09:00"
      },
      "sunday": {
        "close": "19:00",
        "closed": false,
        "open": "11:00"
      },
      "thursday": {
        "close": "21:00",
        "closed": false,
        "open": "10:00"
      },
      "tuesday": {
        "close": "21:00",
        "closed": false,
        "open": "10:00"
      },
      "wednesday": {
        "close": "21:00",
        "closed": false,
        "open": "10:00"
      }
    },
    "service_phone": null,
    "state": "WA",
    "timezone": "America/Los_Angeles",
    "type": "independent",
    "website": "https://carmax.com"
  },
  "meta": {}
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data.dealer_id` | The unique UUID string identifying the dealership. |
| `data.name` | Commercial business name of the dealership location. |
| `data.address.line1` | Street address of the dealership. |
| `data.inventory.used` | Count of active used vehicle listings currently in stock. |
| `data.sales_hours.monday.open` | Monday sales department opening time in 24-hour HH:MM format. |
| `data.fees.statement` | Documented dealer fee position, such as 'no_dealer_fees'. |
| `data.policies[].policy_kind` | Classification of the policy, such as 'dealer_warranty' or 'return_exchange'. |
| `data.policies[].duration_days` | Length of time the policy remains valid, measured in days. |

### Notes

- Requests require a valid `dealer_id` UUID, which can be retrieved using [visor/dealers-search](dealers-search.md).
- If the requested `dealer_id` does not exist in the database, the API returns an HTTP 404 error.
- To view vehicle inventory associated with this dealer, query [visor/dealers-listings](dealers-listings.md).
- Missing contact details, phone numbers, or departmental hours are returned as `null` when not available.
- Data comes from Visor and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/visor/dealers-get.json`](../../../catalog/models/visor/dealers-get.json) · Store page: https://www.sandbase.ai/model/visor/dealers-get
