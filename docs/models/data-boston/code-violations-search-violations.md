# Analyze Boston Code Violations Search Violations API: pricing, parameters and code examples

`data-boston/code-violations-search-violations` · data API · Analyze Boston · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/analyze-boston.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-boston%2Fcode-violations-search-violations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to check a Boston property's code-enforcement history (address, or property_id from a permit) or to watch new open violations (status open, status_since the last day you checked).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-boston%2Fcode-violations-search-violations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-boston%2Fcode-violations-search-violations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-boston/code-violations-search-violations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-boston/code-violations-search-violations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-boston/code-violations-search-violations", {});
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
	result, err := c.Run(ctx, "data-boston/code-violations-search-violations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-boston/code-violations-search-violations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | 5-digit ZIP code (02127). Pattern: ^[0-9]{5}$.  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$.  |
| `status` | string |  | Case-insensitive substring of the status: open or closed.  |
| `violation` | string |  | Case-insensitive substring of the violation description or code section (permit, unsafe, 121.2).  |
| `case_number` | string |  | ISD case number, exact (V91983). Pattern: ^[A-Za-z0-9]+$.  |
| `property_id` | string |  | Boston SAM address id, exact; a permit's property_id (132380). Pattern: ^[0-9]+$.  |
| `neighborhood` | string |  | Case-insensitive substring of the neighborhood or mailing city (East Boston, Dorchester).  |
| `status_since` | string |  | Only rows whose status day is on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `status_until` | string |  | Only rows whose status day is on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `address_param` | string |  | Street line, case-insensitive substring (50 Cromwell Road, 840 Columbus Ave). Text after a comma is ignored; a trailing Street, Avenue, Road, Boulevard, Place and similar becomes ISD's abbreviation (ST, AV, RD, BL,…  |

## Details

This API searches building and property code violations issued by the City of Boston's Inspectional Services Department (ISD). It returns details including case numbers, violation codes, descriptions, resolution statuses, and property identifiers. Queries can be filtered by address, property ID, case number, violation keywords, status, date windows, or neighborhood.

### Use cases

- Check open or historical code enforcement violations against a specific Boston address before purchasing property.
- Cross-reference permit records with ISD property violations using a shared property ID from [data-boston/building-permits-search-permits](building-permits-search-permits.md).
- Monitor newly issued building violations across a neighborhood by filtering for open status and recent dates.
- Track the resolution or closure status of a specific violation case using its ISD case number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-boston/code-violations-search-violations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Street line, case-insensitive substring (50 Cromwell Road, 840 Columbus Ave). Text after a comma is ignored; a trailing Street, Avenue, Road, Boulevard, Place and similar becomes ISD's abbreviation (ST, AV, RD, BL, PL). Ranges are written 140-148 Brookline AV, so a number inside a range does not match. |
| `case_number` | string | No | ISD case number, exact (V91983). Pattern: ^[A-Za-z0-9]+$. |
| `cursor` | string | No | next_cursor from the previous page; repeat the same filters with it. Pattern: ^[0-9]+$. |
| `limit` | number | No | Rows per page. |
| `neighborhood` | string | No | Case-insensitive substring of the neighborhood or mailing city (East Boston, Dorchester). |
| `property_id` | string | No | Boston SAM address id, exact; a permit's property_id (132380). Pattern: ^[0-9]+$. |
| `status` | string | No | Case-insensitive substring of the status: open or closed. |
| `status_since` | string | No | Only rows whose status day is on or after this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `status_until` | string | No | Only rows whose status day is on or before this day, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `violation` | string | No | Case-insensitive substring of the violation description or code section (permit, unsafe, 121.2). |
| `zip` | string | No | 5-digit ZIP code (02127). Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "800a2663-1d6a-46e7-9356-bedb70f5332c",
    "name": "Building and Property Violations",
    "portal": "data.boston.gov",
    "updated_at": "2026-12-28T15:00:02Z",
    "url": "https://data.boston.gov/dataset/building-and-property-violations1"
  },
  "jurisdiction": {
    "county": "Suffolk",
    "name": "Boston",
    "state": "MA"
  },
  "license": {
    "attribution": "City of Boston Inspectional Services Department, via Analyze Boston (data.boston.gov)",
    "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
    "url": "https://opendatacommons.org/licenses/pddl/1-0/"
  },
  "next_cursor": "25",
  "observed_at_ms": 1798473926299,
  "source_url": "https://data.boston.gov/api/3/action/datastore_search_sql?sql=SELECT+case_no%2C+status_dttm%2C+status%2C+code%2C+description%2C+violation_stno%2C+violation_s...",
  "violations": [
    {
      "address": "27 Bellevue ST",
      "case_number": "V958118",
      "city": "Dorchester",
      "code": "105.1",
      "description": "Failure to Obtain Permit",
      "latitude": 42.31093000003491,
      "license": {
        "attribution": "City of Boston Inspectional Services Department, via Analyze Boston (data.boston.gov)",
        "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
        "url": "https://opendatacommons.org/licenses/pddl/1-0/"
      },
      "longitude": -71.06787000168607,
      "property_id": "13850",
      "source_url": "https://data.boston.gov/api/3/action/datastore_search?resource_id=800a2663-1d6a-46e7-9356-bedb70f5332c&filters=%7B%22case_no%22%3A%22V958118%22%7D",
      "state": "MA",
      "status": "Open",
      "status_date": "2026-12-24",
      "ward": "15",
      "zip": "02125"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of violation records returned in the current response page. |
| `next_cursor` | The pagination token to provide in subsequent requests to retrieve the next set of records. |
| `violations[].case_number` | The unique ISD violation case identifier, such as 'V958118'. |
| `violations[].status` | The current state of the violation, typically 'Open' or 'Closed'. |
| `violations[].status_date` | The date when the violation status was recorded or updated, formatted as YYYY-MM-DD. |
| `violations[].code` | The specific building code section cited in the violation, such as '105.1'. |
| `violations[].description` | The descriptive text for the cited violation, such as 'Failure to Obtain Permit'. |
| `violations[].address` | The standardized street address of the cited property using ISD road abbreviations. |
| `violations[].property_id` | The numeric Boston SAM address identifier assigned to the property. |
| `violations[].latitude` | The geographic latitude coordinate of the property in decimal degrees. |

### Notes

- A single ISD case can contain multiple violation items; each violation item appears as its own object in the 'violations' array, resulting in repeated case numbers.
- Use 'property_id' to correlate violations directly with permit data retrieved via [data-boston/building-permits-get-permit](building-permits-get-permit.md).
- Pagination is handled via 'cursor' using the 'next_cursor' value returned from the preceding response, and an empty 'violations' list is returned when no matching records exist.
- Street address searches normalize standard suffixes (like 'Avenue' or 'Road') to ISD abbreviations ('AV', 'RD'), and street number ranges (e.g., '140-148') must be queried explicitly rather than matching an intermediate number.
- Data comes from Analyze Boston and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-boston/code-violations-search-violations.json`](../../../catalog/models/data-boston/code-violations-search-violations.json) · Store page: https://www.sandbase.ai/model/data-boston/code-violations-search-violations
