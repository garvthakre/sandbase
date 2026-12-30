# Washington L&I contractor registrations Search Contractors API: pricing, parameters and code examples

`data-wa/search-contractors` · data API · Washington L&I contractor registrations · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/washington-l-i-contractor-registrations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-wa%2Fsearch-contractors#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find or verify a Washington contractor, list contractors by trade and place, or poll for new registrations (effective_after) and suspensions (suspended_after).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-wa%2Fsearch-contractors#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-wa%2Fsearch-contractors#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-wa/search-contractors"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-wa/search-contractors', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-wa/search-contractors", {});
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
	result, err := c.Run(ctx, "data-wa/search-contractors", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-wa/search-contractors` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Five-digit ZIP of the mailing address. Pattern: ^[0-9]{5}$.  |
| `city` | string |  | City of the mailing address, exact and case-insensitive (Spokane does not match Spokane Valley).  |
| `name` | string |  | Business or primary principal name. Every word must appear (case-insensitive) in the business name or the principal's name, e.g. 'merit electric' or 'carlos guerrero'.  |
| `sort` | string |  | effective_desc: newest registrations first (default). expiration_asc: soonest expiry first. suspend_desc: latest suspension first. name_asc: business name A-Z. Ties break on the registration number.  |
| `limit` | number |  | Limit.  |
| `cursor` | string |  | next_cursor of the previous page, with the same filters and sort. Pattern: ^[0-9]{1,9}\.[0-9a-f]{8}$.  |
| `status` | string |  | active (default) is L&I status ACTIVE; inactive is every other status (expired, suspended, re-licensed, out of business, ...). Defaults to all when suspended_after is set.  |
| `specialty` | string |  | Substring of either specialty (e.g. roofing, general, limited energy, hvac).  |
| `registry_id` | string |  | Exact Washington UBI, nine digits, spaces or hyphens allowed (e.g. 602 569 922). One UBI can hold several registrations. Pattern: ^[0-9]{3}[ -]?[0-9]{3}[ -]?[0-9]{3}$.  |
| `license_type` | string |  | Substring of the licence type (construction, electrical, plumbing, elevator) or its code (CC, EC, PC, LC).  |
| `expires_after` | string |  | Registrations expiring on or after this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `expires_before` | string |  | Registrations expiring on or before this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `license_number` | string |  | Exact L&I registration number, case-insensitive (e.g. MCKINCL942DW). Pattern: ^[A-Za-z0-9*]{6,20}$.  |
| `effective_after` | string |  | Registrations that took effect on or after this date (YYYY-MM-DD). Poll with it for new registrations. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `suspended_after` | string |  | Registrations with a suspension or status change dated on or after this date (YYYY-MM-DD). Poll with it for new suspensions. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API searches Washington State Department of Labor & Industries (L&I) contractor registrations for construction, electrical, plumbing, and elevator trades. It accepts filters such as business or principal names, license numbers, state Unified Business Identifiers (UBI), geographic locations, trades, and registration dates. It returns basic registration records with direct verification links, sorting by newest effective dates by default.

### Use cases

- Verify whether a contractor holds an active Washington State L&I registration before hiring or issuing permits.
- List registered contractors within a specific city or ZIP code filtered by trade specialty such as roofing or electrical.
- Poll for newly active contractor registrations using the effective_after date filter.
- Track recently suspended or status-altered contractor licenses using the suspended_after date filter.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-wa/search-contractors" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | City of the mailing address, exact and case-insensitive (Spokane does not match Spokane Valley). |
| `cursor` | string | No | next_cursor of the previous page, with the same filters and sort. Pattern: ^[0-9]{1,9}\.[0-9a-f]{8}$. |
| `effective_after` | string | No | Registrations that took effect on or after this date (YYYY-MM-DD). Poll with it for new registrations. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `expires_after` | string | No | Registrations expiring on or after this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `expires_before` | string | No | Registrations expiring on or before this date (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `license_number` | string | No | Exact L&I registration number, case-insensitive (e.g. MCKINCL942DW). Pattern: ^[A-Za-z0-9*]{6,20}$. |
| `license_type` | string | No | Substring of the licence type (construction, electrical, plumbing, elevator) or its code (CC, EC, PC, LC). |
| `limit` | number | No | Limit. |
| `name` | string | No | Business or primary principal name. Every word must appear (case-insensitive) in the business name or the principal's name, e.g. 'merit electric' or 'carlos guerrero'. |
| `registry_id` | string | No | Exact Washington UBI, nine digits, spaces or hyphens allowed (e.g. 602 569 922). One UBI can hold several registrations. Pattern: ^[0-9]{3}[ -]?[0-9]{3}[ -]?[0-9]{3}$. |
| `sort` | string | No | effective_desc: newest registrations first (default). expiration_asc: soonest expiry first. suspend_desc: latest suspension first. name_asc: business name A-Z. Ties break on the registration number. |
| `specialty` | string | No | Substring of either specialty (e.g. roofing, general, limited energy, hvac). |
| `status` | string | No | active (default) is L&I status ACTIVE; inactive is every other status (expired, suspended, re-licensed, out of business, ...). Defaults to all when suspended_after is set. |
| `suspended_after` | string | No | Registrations with a suspension or status change dated on or after this date (YYYY-MM-DD). Poll with it for new suspensions. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `zip` | string | No | Five-digit ZIP of the mailing address. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "dataset": {
    "id": "m8qx-ubtq",
    "name": "L&I Contractor License Data - General",
    "portal": "data.wa.gov",
    "updated_at": "2026-12-28T01:36:23Z",
    "url": "https://data.wa.gov/d/m8qx-ubtq"
  },
  "license": {
    "attribution": "Washington State Department of Labor & Industries (L&I), published on data.wa.gov",
    "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
    "url": "http://opendatacommons.org/licenses/pddl/1.0/"
  },
  "next_cursor": "25.2bd068c8",
  "observed_at_ms": 1798441788552,
  "records": [
    {
      "address": "PO BOX 224",
      "bonds": null,
      "business_name": "BICKFERN FENCING & LANDSCAPING",
      "business_type": "Limited Liability Company",
      "city": "LAKE STEVENS",
      "county": null,
      "discipline": null,
      "effective_date": "2026-12-24",
      "expiration_date": "2028-12-24",
      "insurance": null,
      "issue_date": null,
      "license": {
        "attribution": "Washington State Department of Labor & Industries (L&I), published on data.wa.gov",
        "name": "Open Data Commons Public Domain Dedication and License (PDDL)",
        "url": "http://opendatacommons.org/licenses/pddl/1.0/"
      },
      "license_number": "BICKFFL741R4",
      "license_type": "CONSTRUCTION CONTRACTOR",
      "person_name": "ESTUDILLO CONTRERAS, LUIS ALBE",
      "phone": "3606026582",
      "principals": null,
      "registry_id": "606291778",
      "source_url": "https://secure.lni.wa.gov/verify/Detail.aspx?LIC=BICKFFL741R4",
      "specialties": [
        "GENERAL"
      ],
      "state": "WA",
      "status": "ACTIVE",
      "suspend_date": null,
      "zip": "98258"
    }
  ],
  "source_url": "https://data.wa.gov/resource/m8qx-ubtq.json?%24where=statuscode+%3D+%27A%27&%24order=licenseeffectivedate+DESC+NULL+LAST%2C+contractorlicensenumber+ASC&%24li..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of contractor registration records returned in the current response page. |
| `next_cursor` | Opaque pagination cursor string to pass into the cursor parameter of the next request. |
| `records[].license_number` | The exact Washington L&I registration or license identifier (e.g., BICKFFL741R4). |
| `records[].registry_id` | The nine-digit Washington Unified Business Identifier (UBI) associated with the contractor. |
| `records[].business_name` | The registered legal or operating name of the contracting business. |
| `records[].person_name` | The primary principal or individual name associated with the registration. |
| `records[].effective_date` | The date the current registration took effect, formatted as YYYY-MM-DD. |
| `records[].expiration_date` | The date the current registration expires, formatted as YYYY-MM-DD. |
| `records[].status` | The registration status with L&I, such as ACTIVE. |
| `records[].source_url` | The direct URL to view the official license verification details on the Washington L&I website. |

### Notes

- Results return between 1 and 100 records per page, using the `next_cursor` value with identical filter parameters to fetch subsequent pages.
- Date filters (`effective_after`, `expires_after`, `expires_before`, and `suspended_after`) must be formatted as YYYY-MM-DD strings.
- Detailed relation arrays like `principals`, `insurance`, and `bonds` are null in search responses; use [data-wa/get-license](get-license.md) with a `license_number` to retrieve full bonding, insurance, and officer details.
- Data comes from Washington L&I contractor registrations and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-wa/search-contractors.json`](../../../catalog/models/data-wa/search-contractors.json) · Store page: https://www.sandbase.ai/model/data-wa/search-contractors
