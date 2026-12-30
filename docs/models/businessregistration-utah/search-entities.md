# Utah Business Registration Search Entities API: pricing, parameters and code examples

`businessregistration-utah/search-entities` · data API · Utah Business Registration · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/utah-business-registration.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=businessregistration-utah%2Fsearch-entities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Utah entities by name, entity number, principal or registered agent and get their business_id for the detail functions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=businessregistration-utah%2Fsearch-entities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=businessregistration-utah%2Fsearch-entities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "businessregistration-utah/search-entities", "name": "ADOBE INC."}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('businessregistration-utah/search-entities', {'name': 'ADOBE INC.'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("businessregistration-utah/search-entities", {
  "name": "ADOBE INC."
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
	result, err := c.Run(ctx, "businessregistration-utah/search-entities", sandbase.Params{
		"name": "ADOBE INC.",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/businessregistration-utah/search-entities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Entity, DBA or reservation name text (3 characters or more, as the registry requires).  |
| `page` | number |  | 1-based results page (25 rows per page; the registry serves at most 20 pages = 500 rows).  |
| `match` | string |  | How `name` is matched (the form's Starts With / Contains / Exact Match radios).  |
| `status` | string |  | Entity status filter (the form's status dropdown: Active, Inactive, Cancelled, Pending).  |
| `entity_type` | string |  | Entity type key from list_lookup_values(kind: entity_types), e.g. B7 (Domestic Limited Liability Company), B10104 (Domestic Business Corporation), B10310 (Assumed Name (DBA)). Pattern: ^B[0-9]{1,6}$.  |
| `entity_number` | string |  | Public entity number in the registry's full form `<digits>-<4 digits>` (e.g. 12470848-0160). A bare business_id returned no records during reconnaissance.  |
| `principal_name` | string |  | Principal (officer, member, manager) name text, 3 characters or more.  |
| `formation_date_to` | string |  | Latest formation / registration date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `formation_date_from` | string |  | Earliest formation / registration date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `registered_agent_name` | string |  | Registered agent name text, 3 characters or more.  |

## Details

This API searches the Utah business registry and returns paginated records of matching business entities, assumed names (DBAs), and name reservations. Queries can be executed using an entity name, full entity number, principal name, or registered agent name, with optional filters for registration status, entity type, and formation dates. Each matching record includes state identifiers, entity classifications, formation dates, and the internal business ID required for deeper record lookups.

### Use cases

- Look up an entity's internal business ID to retrieve full entity profiles or filing histories.
- Verify the current legal status and registration date of a Utah business.
- Search for businesses associated with a specific principal officer, manager, or registered agent.
- Check existing registered entities and assumed names matching a given text string.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/businessregistration-utah/search-entities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "ADOBE INC."}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_number` | string | No | Public entity number in the registry's full form `<digits>-<4 digits>` (e.g. 12470848-0160). A bare business_id returned no records during reconnaissance. |
| `entity_type` | string | No | Entity type key from list_lookup_values(kind: entity_types), e.g. B7 (Domestic Limited Liability Company), B10104 (Domestic Business Corporation), B10310 (Assumed Name (DBA)). Pattern: ^B[0-9]{1,6}$. |
| `formation_date_from` | string | No | Earliest formation / registration date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `formation_date_to` | string | No | Latest formation / registration date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `match` | string | No | How `name` is matched (the form's Starts With / Contains / Exact Match radios). |
| `name` | string | No | Entity, DBA or reservation name text (3 characters or more, as the registry requires). |
| `page` | number | No | 1-based results page (25 rows per page; the registry serves at most 20 pages = 500 rows). |
| `principal_name` | string | No | Principal (officer, member, manager) name text, 3 characters or more. |
| `registered_agent_name` | string | No | Registered agent name text, 3 characters or more. |
| `status` | string | No | Entity status filter (the form's status dropdown: Active, Inactive, Cancelled, Pending). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "capped": false,
  "count": 1,
  "items_from": 1,
  "items_to": 1,
  "matched_total": null,
  "observed_at_ms": 1798476732557,
  "page": 1,
  "page_count": 1,
  "query": {
    "entity_number": null,
    "entity_type": null,
    "formation_date_from": null,
    "formation_date_to": null,
    "match": "starts_with",
    "name": "ADOBE INC.",
    "principal_name": null,
    "registered_agent_name": null,
    "status": null
  },
  "results": [
    {
      "business_id": "6296390",
      "detail_url": "https://businessregistration.utah.gov/BusinessSearch/BusinessInformation?businessId=6296390",
      "entity_name": "ADOBE INC.",
      "entity_number": "6296390-0143",
      "entity_subtype": "Foreign Corporation",
      "entity_type": "Foreign Business Corporation",
      "file_date": "08/11/2006",
      "file_date_iso": "2006-08-11",
      "filing_datetime": "08/11/2006 12:00 AM",
      "other_name": null,
      "reservation_id": null,
      "status": "Active",
      "status_details": "Current"
    }
  ],
  "source_url": "https://businessregistration.utah.gov/EntitySearch/OnlineEntitySearch",
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `capped` | Boolean flag indicating whether the query exceeded the registry limit of 500 records and was truncated. |
| `total` | Total count of matching records returned for the search query. |
| `results[].business_id` | Internal registry identifier used to fetch comprehensive entity details. |
| `results[].entity_number` | Public registration number formatted as digits followed by a four-digit suffix. |
| `results[].entity_name` | Official registered name of the business entity, DBA, or reservation. |
| `results[].entity_type` | Legal organization category, such as Foreign Business Corporation or Domestic Limited Liability Company. |
| `results[].status` | Primary registration status, such as Active, Inactive, Cancelled, or Pending. |
| `results[].status_details` | Secondary standing description, such as Current or Delinquent. |
| `results[].file_date_iso` | Initial formation or filing date formatted as YYYY-MM-DD. |

### Notes

- Text queries for name, principal_name, and registered_agent_name require at least 3 characters.
- Entity number searches must use the full formatted string (<digits>-<4 digits>) rather than a bare business ID.
- Results return up to 25 items per page and cap at 20 pages (500 records total), setting capped to true if more matches exist.
- Use the returned business_id with [businessregistration-utah/get-entity](get-entity.md) or [businessregistration-utah/get-filing-history](get-filing-history.md) to access full filings.
- Data comes from Utah business registry and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/businessregistration-utah/search-entities.json`](../../../catalog/models/businessregistration-utah/search-entities.json) · Store page: https://www.sandbase.ai/model/businessregistration-utah/search-entities
