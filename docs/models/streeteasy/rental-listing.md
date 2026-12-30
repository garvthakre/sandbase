# StreetEasy Rental Listing API: pricing, parameters and code examples

`streeteasy/rental-listing` · data API · StreetEasy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/streeteasy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=streeteasy%2Frental-listing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details for a known rental: a streeteasy.com/building/<building>/<unit> or /rental/<id> URL, or a listing_id from rental_search.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=streeteasy%2Frental-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=streeteasy%2Frental-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "streeteasy/rental-listing", "listing_id": "5227361"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('streeteasy/rental-listing', {'listing_id': '5227361'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("streeteasy/rental-listing", {
  "listing_id": "5227361"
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
	result, err := c.Run(ctx, "streeteasy/rental-listing", sandbase.Params{
		"listing_id": "5227361",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/streeteasy/rental-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A unit URL such as https://streeteasy.com/building/the-eugene/0ph2r, or https://streeteasy.com/rental/<id>. Pattern: ^https?://(www\.)?streeteasy\.com/(building\|rental)/.  |
| `listing_id` | string |  | StreetEasy's numeric rental listing id. Pattern: ^\d{1,12}$.  |

## Details

Returns detailed data for a single StreetEasy rental listing, including price, unit specifications, fees, broker contacts, price history, and photos. Requests require either a numeric StreetEasy listing ID or a valid rental or unit URL.

### Use cases

- Fetching full listing descriptions, photos, and itemized fees for IDs discovered via streeteasy/rental-search.
- Tracking price drops, days on market, and concessions for specific apartment units over time.
- Verifying move-in costs, application fees, and refundability rules for prospective tenants.
- Extracting listing brokerages, agent license types, and agent names for market research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/streeteasy/rental-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": "5227361"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | string | No | StreetEasy's numeric rental listing id. Pattern: ^\d{1,12}$. |
| `url` | string | No | A unit URL such as https://streeteasy.com/building/the-eugene/0ph2r, or https://streeteasy.com/rental/<id>. Pattern: ^https?://(www\.)?streeteasy\.com/(building/rental)/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agents": [
    {
      "brokerage": "DV Allen Real Estate Services",
      "license_type": "Licensed Real Estate Salesperson",
      "name": "Stephine Richards"
    }
  ],
  "amenities": [
    "FIOS_AVAILABLE"
  ],
  "available_at": "2026-12-28",
  "beds": 2,
  "broker_license": {
    "business_name": "Dv Allen Real Estate Services Llc",
    "license_type": "Limited Liability Broker"
  },
  "building": {
    "id": "45687",
    "name": null,
    "slug": "453-east-45-street-brooklyn",
    "url": "https://streeteasy.com/building/453-east-45-street-brooklyn"
  },
  "city": "BROOKLYN",
  "currency": "USD",
  "days_on_market": 0,
  "description": "-Very Large Rooms -Open Concept living/ Dinning -Modern Kitchen and Bath -Stainless Steel Appliances -High Ceilings -Lots of Closet Space Transportation: B35...",
  "doorman_types": [],
  "due_up_front": null,
  "features": [],
  "fees": [
    {
      "amount": 20,
      "calculation": "FLAT_FEE",
      "category": "move_in",
      "label": "Application fee",
      "max_amount": null,
      "occurrence": "ONE_TIME",
      "refundable": false,
      "requirement": "REQUIRED",
      "timing": "APPLICATION_SUBMISSION"
    }
  ],
  "fireplace_types": [],
  "floor_plans": [],
  "full_baths": 1,
  "furnished_rent": null,
  "half_baths": 0,
  "lease_term_months": null,
  "listed_at": "2026-12-28T00:20:10.000-05:00",
  "listed_by": "DV Allen Real Estate Services",
  "listing_id": "5227361",
  "listing_source": "PARTNER",
  "months_free": null,
  "net_effective_rent": null,
  "no_fee": false,
  "observed_at_ms": 1798442106413,
  "off_market_at": null,
  "on_market_at": "2026-12-28",
  "open_houses": [],
  "parking_types": [],
  "photos": [
    "https://photos.zillowstatic.com/fp/549b12b31b19a89994b29ee56bc7c32d-se_large_800_400.webp"
  ],
  "price": 2800,
  "price_changes": [
    {
      "changed_at": "2026-12-28T00:43:24.000-05:00",
      "price": 2800
    }
  ],
  "private_outdoor_space_types": [],
  "rented_price": null,
  "rooms": 5,
  "security_deposit": null,
  "shared_outdoor_space_types": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price` | Current monthly asking rent expressed as an integer in USD. |
| `no_fee` | Boolean flag indicating whether the listing has no broker fee for the tenant. |
| `days_on_market` | Number of consecutive days the unit has been active on the market. |
| `fees[].amount` | Cost in USD for an itemized fee such as an application fee or security deposit. |
| `fees[].timing` | Listing stage when the fee is due, such as APPLICATION_SUBMISSION or MOVE_IN. |
| `agents[].name` | Full name of the real estate agent representing the rental listing. |
| `price_changes[].changed_at` | ISO 8601 timestamp with timezone offset showing when a listing price modification was recorded. |
| `building.slug` | URL-friendly building identifier used in StreetEasy building addresses. |

### Notes

- Accepts either a numeric `listing_id` up to 12 digits or a full StreetEasy URL matching `/building/<slug>/<unit>` or `/rental/<id>`.
- When a unit URL is submitted, the API resolves to the unit's active rental listing or falls back to its most recent listing.
- To obtain listing IDs across a neighborhood or criteria, use [streeteasy/rental-search](rental-search.md), or inspect whole-property attributes with [streeteasy/building](building.md).
- Data comes from StreetEasy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/streeteasy/rental-listing.json`](../../../catalog/models/streeteasy/rental-listing.json) · Store page: https://www.sandbase.ai/model/streeteasy/rental-listing
