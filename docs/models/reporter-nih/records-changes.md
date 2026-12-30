# NIH RePORTER Records Changes API: pricing, parameters and code examples

`reporter-nih/records-changes` · data API · NIH RePORTER · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-reporter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reporter-nih%2Frecords-changes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Incremental collection: what RePORTER added since the last run (date_added is from 2011-01-01 onward).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Frecords-changes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Frecords-changes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reporter-nih/records-changes", "since": "2026-10-01"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reporter-nih/records-changes', {'since': '2026-10-01'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reporter-nih/records-changes", {
  "since": "2026-10-01"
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
	result, err := c.Run(ctx, "reporter-nih/records-changes", sandbase.Params{
		"since": "2026-10-01",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reporter-nih/records-changes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Records per page (RePORTER maximum 500).  |
| `since` | string | yes | First date_added day, inclusive (YYYY-MM-DD, 2011-01-01 or later). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `until` | string |  | Last day, inclusive. Default: today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `fiscal_year` | number |  | Federal fiscal year of the award records (October to September), e.g. 2025.  |
| `continuation` | string |  | Opaque cursor from the previous page's next_cursor. It pins the range and its total; when RePORTER added rows inside the range since, the call fails with invalid_input at /continuation (issue code publication_changed).…  |
| `agency_ic_admin` | string |  | Administering institute or center abbreviation as RePORTER spells it, e.g. NIGMS, NCI, NIAID (criteria.agencies with is_agency_admin). Pattern: ^[A-Za-z]{2,10}$.  |

## Details

This endpoint returns grant records added to NIH RePORTER within a specified date range. It provides a change feed for newly published projects sorted by application ID, with optional filters for administering agency and fiscal year. RePORTER publishes additions in weekly batches and does not track modifications or deletions through this feed.

### Use cases

- Sync newly added research grant awards into an internal database since a previous ingestion run.
- Monitor newly funded projects administered by a specific institute such as NCI or NIAID.
- Track newly posted awards for a specific federal fiscal year.
- Trigger automated alerts or review pipelines whenever new award batches land in RePORTER.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reporter-nih/records-changes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"since": "2026-10-01"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_ic_admin` | string | No | Administering institute or center abbreviation as RePORTER spells it, e.g. NIGMS, NCI, NIAID (criteria.agencies with is_agency_admin). Pattern: ^[A-Za-z]{2,10}$. |
| `continuation` | string | No | Opaque cursor from the previous page's next_cursor. It pins the range and its total; when RePORTER added rows inside the range since, the call fails with invalid_input at /continuation (issue code publication_changed). Repeat the same range inputs with it. |
| `fiscal_year` | number | No | Federal fiscal year of the award records (October to September), e.g. 2025. |
| `limit` | number | No | Records per page (RePORTER maximum 500). |
| `since` | string | Yes | First date_added day, inclusive (YYYY-MM-DD, 2011-01-01 or later). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `until` | string | No | Last day, inclusive. Default: today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_ic_admin": null,
  "fiscal_year": null,
  "limit": 500,
  "next_cursor": "rnc1|added:2026-10-01..2026-12-28|7665|500",
  "observed_at_ms": 1798473316161,
  "offset": 0,
  "publication_id": "added:2026-10-01..2026-12-28:7665",
  "records": [
    {
      "abstract": "Hepatocellular cancer (HCC) is one of the deadliest cancers worldwide, and its incidence is 10-fold higher in\nmilitary service members, veterans, and their f...",
      "activity_code": "I01",
      "agency": {
        "abbreviation": "VA",
        "code": "VA",
        "name": "Veterans Affairs"
      },
      "agency_code": "VA",
      "appl_id": 10699511,
      "award_amount": null,
      "award_notice_date": "2026-12-15",
      "change_date": "2026-12-19",
      "change_type": "added",
      "contact_pi_name": "KIMCHI, ERIC T.",
      "core_project_num": "I01BX004065",
      "date_added": "2026-12-19",
      "fiscal_year": 2027,
      "funding": {
        "arra_funded": false,
        "award_type": "2",
        "budget_end": "2026-09-30",
        "budget_start": "2025-10-01",
        "cfda_code": "64.054",
        "covid_response": [],
        "direct_cost": null,
        "ic_fundings": [],
        "indirect_cost": null,
        "is_new": true,
        "opportunity_number": "BX-22-001"
      },
      "funding_mechanism": "Non-SBIR/STTR",
      "is_active": true,
      "organization": {
        "city": "COLUMBIA",
        "congressional_district": "MO-03",
        "country": "UNITED STATES",
        "department": null,
        "duns": "082263013",
        "ipf_code": "481123",
        "latitude": 38.93751,
        "longitude": -92.328601,
        "name": "HARRY S. TRUMAN MEMORIAL VA HOSPITAL",
        "state": "MO",
        "type": "Independent Hospitals",
        "uei": "LW3JC7WVEP78",
        "zipcode": "652015275"
      },
      "principal_investigators": [
        {
          "first_name": "Eric",
          "full_name": "Eric T. Kimchi",
          "is_contact_pi": true,
          "last_name": "Kimchi",
          "middle_name": "T.",
          "profile_id": 10035528,
          "title": null
        }
      ],
      "program_officers": [],
      "project_end_date": "2029-09-30",
      "project_num": "2I01BX004065-05",
      "project_start_date": "2025-10-01",
      "public_health_relevance": "Hepatocellular cancer (HCC) is one of the deadliest cancers worldwide, and its incidence is 10-fold higher in\nmilitary service members, veterans, and their f...",
      "publication_id": "added:2026-10-01..2026-12-28:7665",
      "retrieved_at": "2026-12-28T15:55:16Z",
      "source_record_id": "10699511",
      "source_url": "https://reporter.nih.gov/project-details/10699511",
      "spending_categories": [],
      "study_section": {
        "code": "ZRD1",
        "name": "Special Emphasis Panel[ZRD1 ONCC-S (01)]"
      },
      "subproject_id": null,
      "terms": [],
      "title": "Building a New Therapeutic Paradigm for Hepatocellular Cancer by Dissecting the Interaction Between Radiofrequency Ablation, Chemotherapy, and Immunotherapy",
      "url": "https://reporter.nih.gov/project-details/10699511"
    }
  ],
  "removals_note": "RePORTER exposes additions only (criteria.date_added, weekly batches sharing one timestamp; see records_changes). It publishes no update or delete feed: diff...",
  "search_url": "https://reporter.nih.gov/search/Ugzet_4mw0a4qnG0pUD2-w/projects",
  "since": "2026-10-01",
  "total": 7665,
  "until": "2026-12-28"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].appl_id` | Unique integer application identifier assigned by NIH RePORTER. |
| `records[].date_added` | Date the record was added to RePORTER in YYYY-MM-DD format. |
| `records[].change_type` | Type of change event, which is always "added" in this feed. |
| `records[].project_num` | Full project grant number including application type, activity code, institute, serial number, and suffix. |
| `records[].principal_investigators[].full_name` | Full name of an assigned principal investigator. |
| `records[].organization.name` | Name of the recipient institution or hospital receiving the award. |
| `next_cursor` | Opaque pagination cursor string to pass into continuation for the next page of results. |
| `total` | Total number of records matching the query within the requested date range. |

### Notes

- Date parameters `since` and `until` require YYYY-MM-DD format, with `since` accepting dates from 2011-01-01 onward.
- Pagination uses the opaque `next_cursor` passed into `continuation`; if a new batch lands in the range while paginating, the call fails with a `publication_changed` issue code.
- Ranges containing more than 15,000 additions cannot be paginated to completion and must be split into narrower windows, such as single weeks or days.
- This feed only captures new additions; detecting modified or deleted awards requires comparing snapshots using [reporter-nih/records-list](records-list.md).
- Data comes from NIH RePORTER and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reporter-nih/records-changes.json`](../../../catalog/models/reporter-nih/records-changes.json) · Store page: https://www.sandbase.ai/model/reporter-nih/records-changes
