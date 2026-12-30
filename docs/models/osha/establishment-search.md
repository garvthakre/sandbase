# OSHA enforcement data Establishment Search API: pricing, parameters and code examples

`osha/establishment-search` · data API · OSHA enforcement data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/osha-enforcement-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=osha%2Festablishment-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Safety record of a plant, company or supplier: list its OSHA inspections in each state it operates in, then read citations and penalties per activity number with citations, and accident investigations with accidents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=osha%2Festablishment-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=osha%2Festablishment-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "osha/establishment-search", "name": "Zacca Construction", "state": "TX"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('osha/establishment-search', {'name': 'Zacca Construction', 'state': 'TX'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("osha/establishment-search", {
  "name": "Zacca Construction",
  "state": "TX"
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
	result, err := c.Run(ctx, "osha/establishment-search", sandbase.Params{
		"name": "Zacca Construction",
		"state": "TX",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/osha/establishment-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `zip` | string |  | Pattern: ^[0-9]{5}$.  |
| `city` | string |  | Site city, matched exactly ignoring case.  |
| `name` | string | yes | Establishment name or a distinctive part of it.  |
| `naics` | string |  | NAICS code or prefix. Pattern: ^[0-9]{2,6}$.  |
| `state` | string | yes | Two-letter postal code of the inspected site (TX, CA, PR, ...). Pattern: ^[A-Za-z]{2}$.  |
| `cursor` | string |  | next_cursor from a previous page. Pattern: ^o[0-9]{1,6}$.  |
| `status` | string |  | Status.  |
| `opened_to` | string |  | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `page_size` | number |  | Default 25.  |
| `opened_from` | string |  | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `inspection_types` | array |  | Keep only inspections of these DOL types (insp_type A to N). fatality_catastrophe (M) and accident (A) are the accident investigations; complaint (B) and referral (C) are unprogrammed; planned (H) is programmed.…  |

## Details

This API searches OSHA workplace safety inspections for an establishment within a specified state, returning results sorted newest first. Searches require an establishment name and a two-letter state code, with optional filters for city, ZIP code, NAICS code, date range, status, and inspection category. Each entry contains site addresses, activity numbers, case dates, classification codes, and direct links to IMIS inspection reports.

### Use cases

- Evaluating the workplace safety compliance history of a subcontractor or supplier before entering a contract.
- Screening for historical fatal and catastrophic accident investigations by filtering for accident and catastrophe inspection types.
- Monitoring open OSHA enforcement cases and active inspections across company facilities in a given state.
- Extracting inspection activity numbers to retrieve associated citation lines and monetary penalties.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/osha/establishment-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "Zacca Construction", "state": "TX"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | Site city, matched exactly ignoring case. |
| `cursor` | string | No | next_cursor from a previous page. Pattern: ^o[0-9]{1,6}$. |
| `inspection_types` | array<string> | No | Keep only inspections of these DOL types (insp_type A to N). fatality_catastrophe (M) and accident (A) are the accident investigations; complaint (B) and referral (C) are unprogrammed; planned (H) is programmed. Default all types. |
| `naics` | string | No | NAICS code or prefix. Pattern: ^[0-9]{2,6}$. |
| `name` | string | Yes | Establishment name or a distinctive part of it. |
| `opened_from` | string | No | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `opened_to` | string | No | Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `page_size` | number | No | Default 25. |
| `state` | string | Yes | Two-letter postal code of the inspected site (TX, CA, PR, ...). Pattern: ^[A-Za-z]{2}$. |
| `status` | string | No | Status. |
| `zip` | string | No | Pattern: ^[0-9]{5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: U.S. Department of Labor, OSHA",
  "complete": true,
  "index": {
    "age_hours": 539,
    "built_at": "2026-12-05T20:03:37Z",
    "contract": "osha-index/v1",
    "source_last_modified": "2026-12-04T11:00:58Z",
    "stale": true,
    "vintage": "2026-12-05"
  },
  "matched_on": "CONSTRUCTION",
  "next_cursor": null,
  "notice": "U.S. Department of Labor public enforcement data (public domain), rebuilt daily from data.dol.gov bulk files; not an official DOL or OSHA service and implies...",
  "observed_at_ms": 1798441674848,
  "query": {
    "city": null,
    "inspection_types": [],
    "naics": null,
    "name": "Zacca Construction",
    "opened_from": null,
    "opened_to": null,
    "state": "TX",
    "status": null,
    "terms": [
      "ZACCA"
    ],
    "zip": null
  },
  "results": [
    {
      "activity_nr": "347941171",
      "case_close_date": null,
      "case_open_date": "2024-12-17",
      "establishment": {
        "address": {
          "city": "SAN ANTONIO",
          "state": "TX",
          "street": "WONDERLAND PLACE & 211 HWY",
          "zip": "78253"
        },
        "name": "ZACCA CONSTRUCTION, LLC"
      },
      "imis_inspection_nr": "1794117",
      "imis_url": "https://www.osha.gov/ords/imis/establishment.inspection_detail?id=1794117.015",
      "inspection_type": "H",
      "inspection_type_label": "Planned",
      "naics": "237110",
      "ownership": "Private",
      "safety_health": "Safety",
      "scope": "B",
      "scope_label": "Partial",
      "sic": null,
      "status": "open"
    }
  ],
  "schema_version": "1.0.0",
  "source_urls": [
    "https://data.dol.gov/data-catalog/OSHA/inspection/OSHA_inspection.zip"
  ],
  "total_count": 4,
  "upstream_requests": 4,
  "warnings": [
    "the OSHA index was built 2026-12-05T20:03:37Z (vintage 2026-12-05); DOL reissues the source daily, so recent changes may be missing"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].activity_nr` | Unique numeric OSHA inspection activity identifier. |
| `results[].establishment.name` | Recorded operating or legal name of the inspected establishment. |
| `results[].establishment.address.street` | Street address or job site location where the inspection occurred. |
| `results[].case_open_date` | Date the OSHA inspection was opened, in YYYY-MM-DD format. |
| `results[].case_close_date` | Date the inspection case was closed in YYYY-MM-DD format, or null if the case remains open. |
| `results[].inspection_type` | Single-letter OSHA code indicating the inspection reason, such as H for planned or A for accident. |
| `results[].naics` | Six-digit North American Industry Classification System code representing the industry of the site. |
| `results[].status` | Current case status, indicating whether the inspection is open or closed. |
| `results[].imis_url` | Direct link to the official OSHA inspection record on the Department of Labor website. |
| `total_count` | Total number of inspections matching the query parameters. |

### Notes

- The `state` parameter requires a two-letter postal code (such as TX or CA), and date filters (`opened_from`, `opened_to`) require YYYY-MM-DD format.
- Establishment name matching drops legal designations (like LLC or Inc) and punctuation, matching search terms against word prefixes.
- Pagination is handled via `page_size` and passing the `next_cursor` value into the `cursor` parameter on subsequent requests.
- Use the returned `activity_nr` to retrieve associated violations via [osha/citations](citations.md) or incident records via [osha/accidents](accidents.md).
- Data comes from OSHA enforcement data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/osha/establishment-search.json`](../../../catalog/models/osha/establishment-search.json) · Store page: https://www.sandbase.ai/model/osha/establishment-search
