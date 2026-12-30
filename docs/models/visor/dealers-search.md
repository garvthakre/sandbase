# Visor Dealers Search API: pricing, parameters and code examples

`visor/dealers-search` · data API · Visor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/visor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=visor%2Fdealers-search#inspect)

**Price:** variable (reference: $0.2) · **Modes:** sync

Find dealers by state, make, group, or words in the name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.2)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fdealers-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=visor%2Fdealers-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "visor/dealers-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('visor/dealers-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("visor/dealers-search", {});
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
	result, err := c.Run(ctx, "visor/dealers-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/visor/dealers-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive dealer name, website domain, or dealer-group name search string.  |
| `make` | string |  | Comma-separated represented franchise makes or slugs, for example toyota,honda.  |
| `type` | string |  | Dealer type.  |
| `limit` | number |  | Page size. Defaults to 50; maximum 100.  |
| `state` | string |  | Comma-separated two-letter dealer states, for example CA,TX.  |
| `offset` | number |  | Zero-based page offset. Defaults to 0.  |
| `country` | string |  | Dealer country code, for example US.  |
| `dealer_id` | string |  | Comma-separated dealer UUIDs to fetch directly. Accepts up to 100 dealer IDs.  |
| `dealer_group_id` | string |  | Comma-separated current dealer-group IDs. Accepts up to 100 dealer-group IDs.  |

## Details

The Visor Dealers Search API returns profiles of automotive dealerships, including location coordinates, contact details, operating hours, and active vehicle counts. It accepts filters for dealer IDs, geographic regions, represented vehicle makes, dealer groups, or free-text search strings. All filter parameters are optional.

### Use cases

- Locate car dealerships operating within specific states like CA or FL.
- Retrieve all dealership branches tied to a specific dealer group ID.
- Find authorized franchise dealerships selling specific vehicle makes such as Toyota or Honda.
- Identify dealers offering specific customer policies such as limited powertrain warranties or money-back guarantees.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/visor/dealers-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Page size. Defaults to 50; maximum 100. |
| `offset` | number | No | Zero-based page offset. Defaults to 0. |
| `dealer_id` | string | No | Comma-separated dealer UUIDs to fetch directly. Accepts up to 100 dealer IDs. |
| `dealer_group_id` | string | No | Comma-separated current dealer-group IDs. Accepts up to 100 dealer-group IDs. |
| `state` | string | No | Comma-separated two-letter dealer states, for example CA,TX. |
| `country` | string | No | Dealer country code, for example US. |
| `type` | string | No | Dealer type. |
| `make` | string | No | Comma-separated represented franchise makes or slugs, for example toyota,honda. |
| `q` | string | No | Case-insensitive dealer name, website domain, or dealer-group name search string. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "address": {
        "city": null,
        "country": "US",
        "line1": null,
        "postal_code": null,
        "state": null
      },
      "advertises_one_price": true,
      "city": null,
      "country": "US",
      "dealer_group": {
        "dealer_group_id": "dg:carvana",
        "name": "Carvana",
        "website": "https://www.carvana.com"
      },
      "dealer_id": "dd52b1e7-4acf-59b0-845f-bcd705cb6e39",
      "distance_miles": null,
      "fees": null,
      "inventory": {
        "certified": 0,
        "new": 4462,
        "used": 95421
      },
      "latitude": null,
      "listing_count": 99883,
      "longitude": null,
      "makes": [],
      "name": "Carvana",
      "new_car_add_ons": null,
      "phone": null,
      "policies": [
        {
          "applies_to": "used",
          "catches": [
            "$0 deductible in-network for the first 14 days, then $100 in-network and $350 out-of-network"
          ],
          "checked_on": "2026-12-23",
          "deductible_usd": 100,
          "duration_days": 100,
          "duration_months": null,
          "miles": 4189,
          "policy_kind": "dealer_warranty",
          "program_name": "100-Day / 4,189-Mile Limited Warranty",
          "quote": "Every vehicle at Carvana comes with a complimentary limited warranty that is valid for 100 days or 4,189 miles, whichever comes first.",
          "source_url": "https://www.carvana.com/help/extended-coverage-and-repairs/what-is-limited-warranty/",
          "summary": "100-day or 4,189-mile basic and powertrain limited warranty ($0 deductible in-network for first 14 days, $100 in-network after day 14, $350 out-of-network).",
          "unlimited_miles": false,
          "unlimited_time": false
        }
      ],
      "postal_code": null,
      "sales_hours": null,
      "service_phone": null,
      "state": null,
      "timezone": null,
      "type": "online",
      "website": "https://carvana.com"
    }
  ],
  "meta": {},
  "pagination": {
    "limit": 50,
    "next_offset": 50,
    "offset": 0,
    "total": 56572
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].dealer_id` | Unique UUID string identifying the specific dealership profile. |
| `data[].name` | Commercial business name of the dealership. |
| `data[].type` | Operational category of the dealership, such as franchise, independent, or online. |
| `data[].listing_count` | Total count of active vehicle listings tracked for this dealership. |
| `data[].inventory.new` | Number of new vehicles currently counted in the dealership's inventory. |
| `data[].inventory.used` | Number of used vehicles currently counted in the dealership's inventory. |
| `data[].policies[].policy_kind` | Classification of the policy program, such as dealer_warranty or return_exchange. |
| `data[].policies[].duration_days` | Active coverage duration of the policy specified in calendar days. |
| `data[].sales_hours.monday.open` | Opening time for vehicle sales on Monday in 24-hour HH:MM format. |

### Notes

- Use limit to set the page size between 1 and 100 (defaults to 50), paired with zero-based offset for pagination.
- Multiple values for dealer_id, dealer_group_id, state, and make should be passed as comma-separated strings.
- Reported listing_count and inventory breakdowns may differ from figures shown on a dealer's live website.
- To retrieve individual vehicle inventory for a returned dealership, query [visor/dealers-listings](dealers-listings.md).
- Data comes from Visor and is returned as the source publishes it.

### Pricing

$0.2 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/visor/dealers-search.json`](../../../catalog/models/visor/dealers-search.json) · Store page: https://www.sandbase.ai/model/visor/dealers-search
