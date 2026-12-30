# Grants.gov Detail API: pricing, parameters and code examples

`grants/detail` · data API · Grants.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/grants-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=grants%2Fdetail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full Grants.gov opportunity record by stable numeric ID: eligibility, funding amounts, deadlines, amendments, attachments.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=grants%2Fdetail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=grants%2Fdetail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "grants/detail", "opportunity_id": "363779"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('grants/detail', {'opportunity_id': '363779'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("grants/detail", {
  "opportunity_id": "363779"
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
	result, err := c.Run(ctx, "grants/detail", sandbase.Params{
		"opportunity_id": "363779",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/grants/detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `opportunity_id` | string | yes | Stable numeric Grants.gov opportunity ID (the number in https://www.grants.gov/search-results-detail/<id>). Every detail call is a live lookup; there is no cache to bypass.  |

## Details

This API retrieves complete Grants.gov opportunity records using a stable numeric opportunity identifier. Each request performs a real-time lookup returning detailed eligibility guidelines, funding bounds, deadlines, amendments, and downloadable document attachments. To run a query, supply the numeric opportunity_id in the request body.

### Use cases

- Verify applicant eligibility rules and required documentation before starting a grant proposal.
- Track award ceilings, floors, and total estimated funding amounts to evaluate project budgets.
- Extract direct download links and metadata for official Notice of Funding Opportunity (NOFO) attachments.
- Monitor submission closing dates, timeframes, and agency contact details for specific opportunities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/grants/detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"opportunity_id": "363779"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `opportunity_id` | string | Yes | Stable numeric Grants.gov opportunity ID (the number in https://www.grants.gov/search-results-detail/<id>). Every detail call is a live lookup; there is no cache to bypass. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "next_cursor": null,
  "operation": "detail",
  "records": [
    {
      "additional_eligibility_information": "(1) Operating Electric cooperatives described in section 501(c)(12) or 1381(a)(2) of the Internal Revenue Code of 1986 who are currently or have been in the ...",
      "additional_information_description": "RUS ARC Energy Program Website",
      "additional_information_url": "https://www.rd.usda.gov/programs-services/electric-programs/affordable-rural-cooperative-arc-program",
      "agency": {
        "id": "USDA-RUS",
        "name": "Rural Utilities Service",
        "top_level_id": "USDA",
        "top_level_name": "Department of Agriculture"
      },
      "amendment": {
        "history": [],
        "modification_comments": null,
        "modified_fields": [],
        "revision": 2,
        "version": 1
      },
      "archive_date": "2026-12-20",
      "assistance_listing_numbers": [
        "10.758"
      ],
      "assistance_listings": [
        {
          "number": "10.758",
          "program_title": "Affordable Rural Cooperative"
        }
      ],
      "attachments": [
        {
          "attachment_type": "Full Announcement",
          "created_at": "2026-09-01T20:06:05Z",
          "description": "FY2026 ARC Notice of Funding Opportunity",
          "id": "354934",
          "kind": "file",
          "mime_type": "application/pdf",
          "name": "ARC NOFO.pdf",
          "size_bytes": 508488,
          "url": "https://apply07.grants.gov/grantsws/rest/opportunity/att/download/354934"
        }
      ],
      "award_ceiling": "20000000",
      "award_floor": "100000",
      "close_date": "2026-11-20",
      "close_date_explanation": "Letters of Interest must be submitted beginning at 11:59 a.m. ET on October 19, 2026, until 11:59 a.m. ET on November 20, 2026.",
      "contact": {
        "description": "RUS Electric Programs\r\nGrantor",
        "email": "SM.RD.RUS.ARC-Questions@usda.gov",
        "name": "Amy A McWilliams\nGrantor",
        "phone": "2022058663"
      },
      "cost_sharing_required": true,
      "created_at": "2026-10-19T16:01:33Z",
      "currency": "USD",
      "description": "<p>The Rural Utilities Service (RUS or the Agency), a Rural Development (RD) agency of the United States Department of Agriculture (USDA), is soliciting Lett...",
      "detail_level": "full",
      "document_type": "synopsis",
      "eligible_applicant_codes": [
        "25"
      ],
      "eligible_applicants": [
        "Others (see text field entitled \"Additional Information on Eligibility\" for clarification)"
      ],
      "estimated_total_funding": "175000000",
      "expected_number_of_awards": "30",
      "forecast": null,
      "funding_categories": [
        "Energy"
      ],
      "funding_category_codes": [
        "EN"
      ],
      "funding_category_explanation": "Loans\r\nLoan/Grant Combination\r\nGrants",
      "funding_instrument_codes": [
        "O"
      ],
      "funding_instruments": [
        "Other"
      ],
      "opportunity_category": {
        "code": "D",
        "explanation": null,
        "name": "Discretionary"
      },
      "opportunity_id": "363779",
      "opportunity_number": "RUS-ARC-2026",
      "posted_at": "2026-10-19",
      "related_opportunity_ids": [],
      "source_status": "ARCHIVED",
      "source_updated_at": "2026-10-19T16:01:33Z",
      "source_url": "https://www.grants.gov/search-results-detail/363779",
      "status": "archived",
      "title": "Affordable Rural Cooperative (ARC) Energy Program"
    }
  ],
  "retrieved_at": "2026-12-28T06:03:08Z",
  "schema_version": "1.0.0",
  "source_updated_at": "2026-10-19T16:01:33Z",
  "upstream_requests": 1,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].opportunity_id` | The unique numeric Grants.gov opportunity identifier as a string. |
| `records[].agency.name` | The name of the federal agency or sub-agency issuing the grant opportunity. |
| `records[].award_ceiling` | The maximum dollar amount that can be awarded for an individual project under this opportunity. |
| `records[].award_floor` | The minimum dollar amount that can be awarded for an individual project under this opportunity. |
| `records[].close_date` | The closing deadline date for applications, formatted as YYYY-MM-DD. |
| `records[].cost_sharing_required` | A boolean indicating whether applicant matching funds or cost sharing are mandatory. |
| `records[].attachments[].url` | The direct HTTPS download URL for the attached application or guidance file. |
| `records[].attachments[].size_bytes` | The file size of the attachment expressed in bytes. |
| `records[].assistance_listings[].number` | The federal Assistance Listing number (formerly CFDA number) associated with the funding program. |
| `records[].status` | The lifecycle status of the opportunity listing, such as 'archived' or 'posted'. |

### Notes

- The opportunity_id input must be passed as a string matching the numeric ID found in Grants.gov URLs.
- Use [grants/search](search.md) to discover valid opportunity IDs by keyword, date, or category before querying this endpoint.
- Funding amounts such as award_ceiling, award_floor, and estimated_total_funding are returned as numeric strings in USD.
- Data comes from Grants.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/grants/detail.json`](../../../catalog/models/grants/detail.json) · Store page: https://www.sandbase.ai/model/grants/detail
