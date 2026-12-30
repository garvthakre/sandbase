# Hipcamp Land Sites API: pricing, parameters and code examples

`hipcamp/land-sites` · data API · Hipcamp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hipcamp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hipcamp%2Fland-sites#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Dated availability check and price breakdown for a land found by search_lands or land.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fland-sites#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hipcamp%2Fland-sites#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hipcamp/land-sites", "masked_id": "v1qhzdl7"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hipcamp/land-sites', {'masked_id': 'v1qhzdl7'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hipcamp/land-sites", {
  "masked_id": "v1qhzdl7"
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
	result, err := c.Run(ctx, "hipcamp/land-sites", sandbase.Params{
		"masked_id": "v1qhzdl7",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hipcamp/land-sites` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `pets` | number |  | Pets.  |
| `adults` | number |  | Adults.  |
| `arrive` | string |  | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `depart` | string |  | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `children` | number |  | Children.  |
| `masked_id` | string | yes | Hipcamp land maskedId, the 8-character token at the end of a land URL (…-v1qhzdl7). Pattern: ^[a-z0-9]{6,12}$.  |
| `include_unmatched` | boolean |  | Also return sites that do not match the party or dates (is_exact_match false).  |

## Details

This endpoint returns per-site availability, capacity constraints, and itemized price quotes for all individual sites within a designated Hipcamp land property. It requires the property's masked land identifier and accepts optional travel dates and party sizes. When dates are omitted, the endpoint returns one-night price estimates with null availability states.

### Use cases

- Check site-level availability and capacity for a specific party size and date range.
- Display an itemized breakdown of stay costs including cleaning fees, service fees, and occupancy taxes.
- Inspect booking constraints such as minimum night requirements and advance notice thresholds.
- Retrieve base one-night price estimates across all sites when travel dates are not yet selected.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hipcamp/land-sites" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"masked_id": "v1qhzdl7"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `adults` | number | No | Adults. |
| `arrive` | string | No | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `children` | number | No | Children. |
| `depart` | string | No | Calendar date, YYYY-MM-DD, in the land's local time. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `include_unmatched` | boolean | No | Also return sites that do not match the party or dates (is_exact_match false). |
| `masked_id` | string | Yes | Hipcamp land maskedId, the 8-character token at the end of a land URL (…-v1qhzdl7). Pattern: ^[a-z0-9]{6,12}$. |
| `pets` | number | No | Pets. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adults": 1,
  "arrive": null,
  "children": 0,
  "count": 4,
  "depart": null,
  "masked_id": "v1qhzdl7",
  "observed_at_ms": 1798473167007,
  "pets": 0,
  "sites": [
    {
      "accommodation_keys": [
        "house"
      ],
      "accommodation_type": "a-frame",
      "advance_notice_hours": 12,
      "available_sites": null,
      "base_capacity": 2,
      "booking_restriction_reason": null,
      "campsites_count": 1,
      "id": "1067082",
      "is_available": null,
      "is_exact_match": true,
      "is_instant_bookable": true,
      "max_capacity": 3,
      "max_nights": 29,
      "min_nights": 1,
      "name": "Cabin 1",
      "quote": {
        "additional_guests_fee": null,
        "cleaning_fee": {
          "amount": 25,
          "formatted": "$25.00",
          "symbol": "$"
        },
        "fees": [],
        "is_discounted": true,
        "occupancy_tax": {
          "amount": 20.28,
          "formatted": "$20.28",
          "symbol": "$"
        },
        "price_per_night": {
          "amount": 144,
          "formatted": "$144.00",
          "symbol": "$"
        },
        "price_per_night_base": {
          "amount": 160,
          "formatted": "$160.00",
          "symbol": "$"
        },
        "service_fee": {
          "amount": 25.97,
          "formatted": "$25.97",
          "symbol": "$"
        },
        "service_fee_tax": {
          "amount": 0,
          "formatted": "$0.00",
          "symbol": "$"
        },
        "total_nights_discount": {
          "amount": -16,
          "formatted": "-$16.00",
          "symbol": "$"
        },
        "total_nights_price": {
          "amount": 144,
          "formatted": "$144.00",
          "symbol": "$"
        },
        "total_price": {
          "amount": 215.25,
          "formatted": "$215.25",
          "symbol": "$"
        },
        "total_price_per_night": {
          "amount": 215.25,
          "formatted": "$215.25",
          "symbol": "$"
        }
      }
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of sites returned for the specified land. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the site data and pricing quotes were captured. |
| `sites[].id` | Unique string identifier for the individual site. |
| `sites[].is_available` | Availability status for the specified dates and party size, or null if no dates were requested. |
| `sites[].min_nights` | Minimum number of consecutive nights required to book the site. |
| `sites[].advance_notice_hours` | Minimum lead time in hours required between booking and check-in. |
| `sites[].quote.total_price.amount` | Total displayed stay cost including nightly rates, fees, and taxes as a decimal number. |
| `sites[].quote.cleaning_fee.amount` | Cleaning fee charged for the stay as a decimal number. |
| `sites[].quote.occupancy_tax.amount` | Local occupancy tax charged for the stay as a decimal number. |

### Notes

- Dates for arrive and depart must be provided in YYYY-MM-DD format based on the property's local time zone.
- Without arrive and depart parameters, is_available remains null and the quote reflects a one-night estimate.
- Set include_unmatched to true to return sites that do not accommodate the requested party size or stay duration.
- You can find property masked_id values using [hipcamp/search-lands](search-lands.md) or [hipcamp/land](land.md).
- Data comes from Hipcamp and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hipcamp/land-sites.json`](../../../catalog/models/hipcamp/land-sites.json) · Store page: https://www.sandbase.ai/model/hipcamp/land-sites
