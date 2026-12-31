# Utah Business Registration Entity Details API: pricing, parameters and code examples

`businessregistration-utah/get-entity` · data API · Utah Business Registration · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/utah-business-registration.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=businessregistration-utah%2Fget-entity#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a business_id (and reservation_id for a Name Reservation row) from search_entities and need the registration record, registered agent, principals or addresses.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=businessregistration-utah%2Fget-entity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=businessregistration-utah%2Fget-entity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "businessregistration-utah/get-entity", "business_id": "6296390"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('businessregistration-utah/get-entity', {'business_id': '6296390'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("businessregistration-utah/get-entity", {
  "business_id": "6296390"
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
	result, err := c.Run(ctx, "businessregistration-utah/get-entity", sandbase.Params{
		"business_id": "6296390",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/businessregistration-utah/get-entity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `business_id` | string | yes | The registry's internal business id (digits, e.g. 12470848; the part before the dash of an entity number), or a pasted BusinessSearch/BusinessInformation URL carrying businessId=.  |
| `reservation_id` | string |  | For Name Reservation rows: the reservation_id of the search row. Omit (or pass 0) for entities. Pattern: ^[0-9]{1,12}$.  |
| `principals_page` | number |  | 1-based page of the principals grid (5 rows per page). Every other section is the same on every page.  |

## Details

This endpoint returns the complete Utah business registry details for a specific entity or name reservation, including legal status, formation dates, registered agent details, addresses, and listed principals. It requires a registry `business_id` (obtained from entity search), along with an optional `reservation_id` for name reservations and a `principals_page` number to paginate through officers.

### Use cases

- Verify the active standing, jurisdiction, and legal structure of a business registered in Utah.
- Identify current corporate officers and directors along with their reported addresses.
- Retrieve service-of-process contact details and street addresses for a company's registered agent.
- Extract physical and mailing addresses for compliance audits and background checks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/businessregistration-utah/get-entity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"business_id": "6296390"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `business_id` | string | Yes | The registry's internal business id (digits, e.g. 12470848; the part before the dash of an entity number), or a pasted BusinessSearch/BusinessInformation URL carrying businessId=. |
| `principals_page` | number | No | 1-based page of the principals grid (5 rows per page). Every other section is the same on every page. |
| `reservation_id` | string | No | For Name Reservation rows: the reservation_id of the search row. Omit (or pass 0) for entities. Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "addresses": [
    {
      "address": "345 Park Ave, San Jose, CA, 95110 - 2704, USA",
      "type": "Physical Address",
      "updated": "7/8/2026 4:22:38 AM"
    }
  ],
  "business_id": "6296390",
  "domicile_name": "N/A",
  "duration_date": "Perpetual",
  "entity_name": "ADOBE INC.",
  "entity_number": "6296390-0143",
  "entity_subtype": "Foreign Corporation",
  "entity_type": "Foreign Business Corporation",
  "formation_date": "08/11/2006",
  "formation_date_iso": "2006-08-11",
  "jurisdiction": "DE",
  "last_renewed_date": "07/08/2026",
  "observed_at_ms": 1798473433940,
  "other_fields": {},
  "other_tables": {},
  "principals": [
    {
      "address": "345 Park Ave, San Jose, CA, 95110 - 2704, USA",
      "last_updated": "07/08/2026",
      "name": "Dan Durn",
      "title": "Chief Financial Officer"
    }
  ],
  "principals_page": 1,
  "principals_page_count": 3,
  "principals_total": 15,
  "profession": "N/A",
  "registered_agent": {
    "business_id": "7156715",
    "entity_number": "7156715-0250",
    "last_updated": "7/8/2026 4:22:39 AM",
    "name": "CORPORATION SERVICE COMPANY",
    "status": "Active",
    "street_address": "15 WEST SOUTH TEMPLE, SUITE 600, Salt Lake City, UT, 84101, USA"
  },
  "renew_by_date": "08/31/2027",
  "reservation_id": null,
  "source_url": "https://businessregistration.utah.gov/BusinessSearch/BusinessInformation?businessId=6296390",
  "status": "Active",
  "status_details": "Current",
  "status_updated_on": "07/08/2026"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entity_name` | The full legal registered name of the business entity in Utah. |
| `entity_number` | The complete Utah entity identifier, typically consisting of the business ID followed by a dash and suffix. |
| `formation_date_iso` | The date when the entity was originally formed or registered, formatted as YYYY-MM-DD. |
| `status` | The current operational status of the entity, such as 'Active'. |
| `renew_by_date` | The deadline date by which the entity must submit its next renewal filing, in MM/DD/YYYY format. |
| `registered_agent.name` | Name of the entity or individual serving as the designated registered agent for service of process. |
| `registered_agent.street_address` | The full street address on file for the entity's registered agent. |
| `addresses[]` | List of reported addresses for the entity, including address type and last update timestamp. |
| `principals[]` | List of company principals, including officer names, corporate titles, addresses, and update dates. |
| `principals_total` | Total count of principals recorded across all pages for the business. |

### Notes

- Input `business_id` can be retrieved using [businessregistration-utah/search-entities](search-entities.md) and accepts either numeric IDs or full registry URLs containing `businessId=`.
- The principals list is paginated at 5 rows per page; set `principals_page` to retrieve subsequent pages while the rest of the entity data remains unchanged.
- The `reservation_id` parameter is only required when looking up a Name Reservation record; otherwise, omit it or pass 0.
- Data comes from Utah business registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/businessregistration-utah/get-entity.json`](../../../catalog/models/businessregistration-utah/get-entity.json) · Store page: https://www.sandbase.ai/model/businessregistration-utah/get-entity
