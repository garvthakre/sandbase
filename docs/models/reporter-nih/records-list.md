# NIH RePORTER Records List API: pricing, parameters and code examples

`reporter-nih/records-list` · data API · NIH RePORTER · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-reporter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reporter-nih%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collect every award of one fiscal year and institute for a downstream table; page with continuation until meta.page.continuation is exhausted.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reporter-nih/records-list", "fiscal_year": 2025}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reporter-nih/records-list', {'fiscal_year': 2025})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reporter-nih/records-list", {
  "fiscal_year": 2025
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
	result, err := c.Run(ctx, "reporter-nih/records-list", sandbase.Params{
		"fiscal_year": 2025,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reporter-nih/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Records per page (RePORTER maximum 500; a full record is about 9 KB).  |
| `fiscal_year` | number | yes | Federal fiscal year of the award records (October to September), e.g. 2025.  |
| `continuation` | string |  | Opaque cursor from the previous page's meta.page.next_cursor (also next_cursor in the output). It pins the segment, its total and newest date_added; when RePORTER has loaded or removed rows since, the call fails with…  |
| `activity_code` | string |  | Sub-segment: only records with this NIH activity code (e.g. R01). Alternative split when the segment exceeds 15,000 rows. Pattern: ^[A-Za-z0-9]{3}$.  |
| `agency_ic_admin` | string |  | Administering institute or center abbreviation as RePORTER spells it, e.g. NIGMS, NCI, NIAID (criteria.agencies with is_agency_admin). Pattern: ^[A-Za-z]{2,10}$.  |
| `award_notice_month` | string |  | Sub-segment: only records whose notice of award is dated in this calendar month (YYYY-MM), from source_status.split_plan. Use when the segment exceeds 15,000 rows. Pattern: ^[0-9]{4}-[0-9]{2}$.  |

## Details

This API retrieves comprehensive award and project records from NIH RePORTER for a specific administering institute and fiscal year. Results are ordered ascending by application ID and returned in pages of up to 500 complete project records, including subprojects. Calls require the administering institute code and fiscal year, and support cursor-based pagination for deep retrieval.

### Use cases

- Build downstream relational tables containing every grant awarded by an institute for a given fiscal year.
- Track total direct and indirect research funding allocations across specific academic departments and institutions.
- Audit active principal investigator profiles and contact details funded under designated NIH mechanisms.
- Export complete project abstracts and public health relevance narratives for biomedical text mining.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reporter-nih/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agency_ic_admin": "NIGMS", "fiscal_year": 2025}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `activity_code` | string | No | Sub-segment: only records with this NIH activity code (e.g. R01). Alternative split when the segment exceeds 15,000 rows. Pattern: ^[A-Za-z0-9]{3}$. |
| `agency_ic_admin` | string | No | Administering institute or center abbreviation as RePORTER spells it, e.g. NIGMS, NCI, NIAID (criteria.agencies with is_agency_admin). Pattern: ^[A-Za-z]{2,10}$. |
| `award_notice_month` | string | No | Sub-segment: only records whose notice of award is dated in this calendar month (YYYY-MM), from source_status.split_plan. Use when the segment exceeds 15,000 rows. Pattern: ^[0-9]{4}-[0-9]{2}$. |
| `continuation` | string | No | Opaque cursor from the previous page's meta.page.next_cursor (also next_cursor in the output). It pins the segment, its total and newest date_added; when RePORTER has loaded or removed rows since, the call fails with invalid_input at /continuation (issue code publication_changed) instead of mixing publications. Repeat the same segment inputs with it. |
| `fiscal_year` | number | Yes | Federal fiscal year of the award records (October to September), e.g. 2025. |
| `limit` | number | No | Records per page (RePORTER maximum 500; a full record is about 9 KB). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "activity_code": null,
  "agency_ic_admin": "NIGMS",
  "award_notice_month": null,
  "fiscal_year": 2025,
  "limit": 500,
  "newest_date_added": "2026-12-12T17:04:01",
  "next_cursor": "rnl1|2025:NIGMS|7376|2026-12-12T17:04:01|500",
  "observed_at_ms": 1798476643415,
  "offset": 0,
  "publication_id": "2025:NIGMS:7376:2026-12-12T17:04:01",
  "records": [
    {
      "abstract": "Project Summary\nProline hydroxylation (Hyp) is a fundamental posttranslational modification and regulatory mechanism that are\nhighly responsive to the change...",
      "activity_code": "R35",
      "agency": {
        "abbreviation": "NIGMS",
        "code": "GM",
        "name": "National Institute of General Medical Sciences"
      },
      "agency_code": "NIH",
      "appl_id": 10764812,
      "award_amount": 384375,
      "award_notice_date": "2025-08-08",
      "contact_pi_name": "CHEN, YUE",
      "core_project_num": "R35GM124896",
      "date_added": "2025-08-09",
      "fiscal_year": 2025,
      "funding": {
        "arra_funded": false,
        "award_type": "5",
        "budget_end": "2026-01-31",
        "budget_start": "2025-02-01",
        "cfda_code": "93.859",
        "covid_response": [],
        "direct_cost": 250000,
        "ic_fundings": [
          {
            "abbreviation": "NIGMS",
            "code": "GM",
            "direct_cost": 250000,
            "fiscal_year": 2025,
            "indirect_cost": 134375,
            "name": "National Institute of General Medical Sciences",
            "total_cost": 384375
          }
        ],
        "indirect_cost": 134375,
        "is_new": false,
        "opportunity_number": "PAR-19-367"
      },
      "funding_mechanism": "Non-SBIR/STTR",
      "is_active": false,
      "organization": {
        "city": "MINNEAPOLIS",
        "congressional_district": "MN-05",
        "country": "UNITED STATES",
        "department": "BIOCHEMISTRY",
        "duns": "555917996",
        "ipf_code": "1450402",
        "latitude": 44.975143,
        "longitude": -93.227003,
        "name": "UNIVERSITY OF MINNESOTA",
        "state": "MN",
        "type": "SCHOOLS OF MEDICINE",
        "uei": "KABJZBBJ4B54",
        "zipcode": "554552070"
      },
      "principal_investigators": [
        {
          "first_name": "Yue",
          "full_name": "Yue Chen",
          "is_contact_pi": true,
          "last_name": "Chen",
          "middle_name": null,
          "profile_id": 10989892,
          "title": "ASSOCIATE PROFESSOR"
        }
      ],
      "program_officers": [
        {
          "first_name": "OLEG",
          "full_name": "OLEG BARSKI",
          "last_name": "BARSKI"
        }
      ],
      "project_end_date": "2029-01-31",
      "project_num": "5R35GM124896-07",
      "project_start_date": "2017-09-01",
      "public_health_relevance": "PROJECT NARRATIVE\nDysregulation of hypoxia-response pathways has been widely implicated in the development of cancer and\nmetabolic diseases. The proposed res...",
      "publication_id": "2025:NIGMS:7376:2026-12-12T17:04:01",
      "retrieved_at": "2026-12-28T16:50:43Z",
      "source_record_id": "10764812",
      "source_url": "https://reporter.nih.gov/project-details/10764812",
      "spending_categories": [
        "Biotechnology"
      ],
      "study_section": {
        "code": "MRAB",
        "name": "Maximizing Investigators' Research Award B Study Section[MRAB]"
      },
      "subproject_id": null,
      "terms": [
        "Biochemical"
      ],
      "title": "Functional Dissection of Metabolic-Sensing Proline Hydroxylation Pathways",
      "url": "https://reporter.nih.gov/project-details/10764812"
    }
  ],
  "search_url": "https://reporter.nih.gov/search/GEWz6z8A70KkkleqX1ANXA/projects",
  "total": 7376
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Identifier encoding the fiscal year, institute, total record count, and timestamp used to pin the dataset version during pagination. |
| `next_cursor` | Opaque continuation cursor string passed to subsequent requests to fetch the next page of records. |
| `records[].appl_id` | Unique integer application identifier assigned to the NIH grant application. |
| `records[].award_amount` | Total dollar amount awarded to the project for the specified budget period, in US dollars. |
| `records[].award_notice_date` | Calendar date when the notice of award was issued, formatted as YYYY-MM-DD. |
| `records[].funding.direct_cost` | Portion of the grant allocation designated for direct research expenses, in US dollars. |
| `records[].organization.uei` | 12-character Unique Entity Identifier assigned to the grantee organization by SAM.gov. |
| `records[].principal_investigators[].profile_id` | Numeric profile identifier for the investigator within the NIH eRA Commons system. |
| `records[].subproject_id` | Subproject identifier for multi-project awards, or null if the award is a standalone project. |

### Notes

- Page through results by passing the `next_cursor` value into the `continuation` parameter along with the original segment inputs; requests fail with `publication_changed` if the underlying publication changes mid-pagination.
- Requests for segments containing more than 15,000 records return an `invalid_input` error with reason `segment_too_large`; split these segments using `award_notice_month` (YYYY-MM) derived from [reporter-nih/source-status](source-status.md) or by filtering on `activity_code`.
- The `limit` parameter caps at 500 records per page, and segments containing zero matching records respond with a `not_found` error status.
- Data comes from NIH RePORTER and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reporter-nih/records-list.json`](../../../catalog/models/reporter-nih/records-list.json) · Store page: https://www.sandbase.ai/model/reporter-nih/records-list
