# US EPA ECHO Enforcement Cases Search Enforcement Cases API: pricing, parameters and code examples

`echo-epa/enforcement-cases-search-enforcement-cases` · data API · US EPA ECHO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-epa-echo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=echo-epa%2Fenforcement-cases-search-enforcement-cases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Due diligence on a company or supplier: has EPA or a state taken it to court or issued a penalty order, under which law, and how much it paid.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Fenforcement-cases-search-enforcement-cases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Fenforcement-cases-search-enforcement-cases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "echo-epa/enforcement-cases-search-enforcement-cases", "name": "Honda"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('echo-epa/enforcement-cases-search-enforcement-cases', {'name': 'Honda'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("echo-epa/enforcement-cases-search-enforcement-cases", {
  "name": "Honda"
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
	result, err := c.Run(ctx, "echo-epa/enforcement-cases-search-enforcement-cases", sandbase.Params{
		"name": "Honda",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/echo-epa/enforcement-cases-search-enforcement-cases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Facility ZIP code. Pattern: ^[0-9]{5}$.  |
| `city` | string |  | Facility city.  |
| `lead` | string |  | Lead.  |
| `name` | string |  | Words matched anywhere in the case name, facility name or defendant name (see `name_fields`).  |
| `page` | number |  | Page.  |
| `sort` | string |  | Descending by `settlement_date`, `filed_date` or `federal_penalty`.  |
| `limit` | number |  | Limit.  |
| `naics` | array |  | Primary NAICS codes or prefixes, any of which may match.  |
| `state` | string |  | Facility state or territory code. Pattern: ^[A-Za-z]{2}$.  |
| `date_to` | string |  | Cases with any milestone on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `statute` | string |  | Statute.  |
| `category` | string |  | `judicial` (civil judicial, through DOJ) or `administrative_formal` (penalty orders, consent agreements).  |
| `date_from` | string |  | Cases with any milestone (filed, settled, closed, ...) on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `name_fields` | array |  | Where `name` is matched; all three by default.  |
| `registry_id` | string |  | Cases covering this 12-digit FRS facility. Pattern: ^[0-9]{12}$.  |
| `federal_penalty_over` | number |  | Total federal penalty above this many US dollars.  |

## Details

This endpoint searches civil judicial and administrative formal enforcement cases brought by the EPA and state environmental agencies. It accepts criteria including entity or case name, geographic location, FRS registry ID, NAICS codes, environmental statutes, milestone date ranges, and minimum penalties. The response returns matching enforcement records alongside aggregate breakdown counts by statute and case type.

### Use cases

- Conducting environmental compliance due diligence on corporate acquisition targets or suppliers.
- Auditing state and federal financial penalties assessed against a specific company across multiple facilities.
- Tracking Clean Water Act and Clean Air Act formal enforcement trends within specific NAICS industry codes.
- Monitoring recently lodged, filed, or settled civil enforcement actions within a specific state or ZIP code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/echo-epa/enforcement-cases-search-enforcement-cases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Honda"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | `judicial` (civil judicial, through DOJ) or `administrative_formal` (penalty orders, consent agreements). |
| `city` | string | No | Facility city. |
| `date_from` | string | No | Cases with any milestone (filed, settled, closed, ...) on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Cases with any milestone on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `federal_penalty_over` | number | No | Total federal penalty above this many US dollars. |
| `lead` | string | No | Lead. |
| `limit` | number | No | Limit. |
| `naics` | array<string> | No | Primary NAICS codes or prefixes, any of which may match. |
| `name` | string | No | Words matched anywhere in the case name, facility name or defendant name (see `name_fields`). |
| `name_fields` | array<string> | No | Where `name` is matched; all three by default. |
| `page` | number | No | Page. |
| `registry_id` | string | No | Cases covering this 12-digit FRS facility. Pattern: ^[0-9]{12}$. |
| `sort` | string | No | Descending by `settlement_date`, `filed_date` or `federal_penalty`. |
| `state` | string | No | Facility state or territory code. Pattern: ^[A-Za-z]{2}$. |
| `statute` | string | No | Statute. |
| `zip` | string | No | Facility ZIP code. Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cases": [
    {
      "activity_id": "3605179161",
      "case_name": "2024-30396-A",
      "case_number": "IN000A200294613",
      "case_report_url": "https://echo.epa.gov/enforcement-case-report?id=IN000A200294613",
      "category": "Administrative - Formal",
      "category_code": "AFR",
      "compliance_action_cost": 0,
      "cost_recovery": 0,
      "court_docket": null,
      "date_closed": null,
      "date_filed": null,
      "date_lodged": null,
      "doj_docket": null,
      "federal_facility": false,
      "federal_penalty": 0,
      "lead": "State",
      "outcome": null,
      "pollutants": "VOLATILE ORGANIC COMPOUNDS (VOCS)",
      "primary_law": "CAA",
      "primary_naics": "336111",
      "primary_section": "OTHER",
      "primary_sic": "3711",
      "sep_categories": [],
      "sep_cost": 0,
      "settlement_date": "2026-08-25",
      "settlements": 1,
      "state_local_penalty": 22400,
      "status": "Resolved",
      "statutes": [
        "CAA"
      ]
    }
  ],
  "limit": 20,
  "next_page": 2,
  "observed_at_ms": 1798442294771,
  "page": 1,
  "summary": {
    "administrative_formal": 54,
    "caa": 16,
    "cercla": 15,
    "cwa": 18,
    "epcra": 4,
    "federal_facility": 0,
    "fifra": 1,
    "judicial": 8,
    "rcra": 1,
    "sdwa": 8,
    "tsca": 0,
    "with_federal_penalty": 17,
    "with_sep": 2
  },
  "total": 62
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cases[].case_number` | Unique tracking number assigned to the civil enforcement case. |
| `cases[].case_name` | Title or defendant reference for the enforcement action, or null if unrecorded. |
| `cases[].category` | Civil enforcement classification, such as 'Administrative - Formal' or judicial. |
| `cases[].primary_law` | Primary federal environmental statute involved in the case (for example, CAA or CWA). |
| `cases[].settlement_date` | Date the case settlement was concluded, formatted as YYYY-MM-DD. |
| `cases[].federal_penalty` | Assessed federal civil penalty amount in US dollars. |
| `cases[].state_local_penalty` | Assessed state or local penalty amount in US dollars. |
| `summary.with_federal_penalty` | Total count of returned cases across all pages that incurred a federal penalty. |
| `total` | Total number of enforcement cases matching the search parameters. |

### Notes

- Milestone date filters (date_from and date_to) require YYYY-MM-DD format, state requires a 2-letter postal abbreviation, and registry_id requires a 12-digit string.
- Results are paginated using page and limit parameters, with next_page indicating the next sequential page or null when on the final page.
- Only civil judicial and administrative formal cases are covered; criminal enforcement cases are excluded.
- To look up full details for an individual case record, use [echo-epa/enforcement-cases-enforcement-case](enforcement-cases-enforcement-case.md), or search originating sites using [echo-epa/facilities-search-facilities](facilities-search-facilities.md).
- Data comes from US EPA ECHO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/echo-epa/enforcement-cases-search-enforcement-cases.json`](../../../catalog/models/echo-epa/enforcement-cases-search-enforcement-cases.json) · Store page: https://www.sandbase.ai/model/echo-epa/enforcement-cases-search-enforcement-cases
