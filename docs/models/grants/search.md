# Grants.gov Opportunity Search API: pricing, parameters and code examples

`grants/search` · data API · Grants.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/grants-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=grants%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Grants.gov funding opportunities by keyword, agency, status, eligibility, funding category, assistance listing and posted-date window; one page of summary records (or full records with expand).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=grants%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=grants%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "grants/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('grants/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("grants/search", {});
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
	result, err := c.Run(ctx, "grants/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/grants/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Ordering. A publication-date window requires posted_desc.  |
| `query` | string |  | Keyword(s) matched by Grants.gov full-text search over title, number, description and agency. Separate words are matched with OR (`community solar` returns every notice mentioning either word); wrap a multi-word…  |
| `cursor` | string |  | next_cursor from a previous response with the same filters. Cursors from a different filter set, malformed cursors, or cursors beyond depth 10000 are rejected with invalid_input.  |
| `expand` | boolean |  | Fetch the full detail record for every hit (one extra upstream request each; requires page_size <= 20).  |
| `statuses` | array |  | Normalized status. posted = open for applications (source `posted`); forecast = planned, not yet open (source `forecasted`); closed = deadline passed, still listed (source `closed`); archived = removed from the public…  |
| `page_size` | number |  | Page size.  |
| `agency_ids` | array |  | Grants.gov agency codes (e.g. HHS-NIH11, NSF, USDA-RUS). Department-level codes without a hyphen (e.g. HHS, DOD) are expanded to all sub-agencies using one extra facet request. Use `facets` to list codes.  |
| `published_to` | string |  | Latest posted date (inclusive), YYYY-MM-DD. Must not be earlier than published_from. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `eligibilities` | array |  | Two-digit Grants.gov applicant eligibility codes, e.g. 00 State governments, 01 County governments, 02 City or township governments, 04 Special district governments, 05 Independent school districts, 06 Public and State…  |
| `published_from` | string |  | Earliest posted date (inclusive), YYYY-MM-DD. The source has no date filter, so a window forces posted_desc sort and scans up to 5 upstream pages (500 records) per call, resuming via next_cursor. Pattern:…  |
| `funding_categories` | array |  | Grants.gov funding activity category codes, e.g. AG Agriculture, AR Arts, BC Business and Commerce, CD Community Development, CP Consumer Protection, DPR Disaster Prevention and Relief, ED Education, ELT…  |
| `opportunity_number` | string |  | Exact-ish funding opportunity number filter (source oppNum).  |
| `funding_instruments` | array |  | G Grant, CA Cooperative Agreement, PC Procurement Contract, O Other.  |
| `assistance_listing_number` | string |  | Assistance Listing (CFDA) number, e.g. 10.757. Pattern: ^[0-9]{2}\.[0-9]{3}$.  |

## Details

This API searches federal grant opportunities on Grants.gov and returns a paginated list of funding notice records. Queries can be filtered by keyword, issuing agency, applicant eligibility, funding category, assistance listing number, opportunity status, and publication date range. An empty request returns the most recently published grant notices.

### Use cases

- Find open grant solicitations matching targeted search terms and subject areas.
- Monitor newly published grant notices from specific federal departments or agencies.
- Filter active federal opportunities restricted to specific applicant types, such as universities or non-profits.
- Retrieve opportunities linked to a designated Assistance Listing (CFDA) number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/grants/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency_ids` | array<string> | No | Grants.gov agency codes (e.g. HHS-NIH11, NSF, USDA-RUS). Department-level codes without a hyphen (e.g. HHS, DOD) are expanded to all sub-agencies using one extra facet request. Use `facets` to list codes. |
| `assistance_listing_number` | string | No | Assistance Listing (CFDA) number, e.g. 10.757. Pattern: ^[0-9]{2}\.[0-9]{3}$. |
| `cursor` | string | No | next_cursor from a previous response with the same filters. Cursors from a different filter set, malformed cursors, or cursors beyond depth 10000 are rejected with invalid_input. |
| `eligibilities` | array<string> | No | Two-digit Grants.gov applicant eligibility codes, e.g. 00 State governments, 01 County governments, 02 City or township governments, 04 Special district governments, 05 Independent school districts, 06 Public and State controlled institutions of higher education, 07 Native American tribal governments (Federally recognized), 08 Public housing authorities/Indian housing authorities, 11 Native American tribal organizations (other than Federally recognized), 12 Nonprofits having a 501(c)(3) status, 13 Nonprofits without 501(c)(3), 20 Private institutions of higher education, 21 Individuals, 22 For profit organizations other than small businesses, 23 Small businesses, 25 Others, 99 Unrestricted. Any code matches (OR). |
| `expand` | boolean | No | Fetch the full detail record for every hit (one extra upstream request each; requires page_size <= 20). |
| `funding_categories` | array<string> | No | Grants.gov funding activity category codes, e.g. AG Agriculture, AR Arts, BC Business and Commerce, CD Community Development, CP Consumer Protection, DPR Disaster Prevention and Relief, ED Education, ELT Employment/Labor/Training, EN Energy, ENV Environment, FN Food and Nutrition, HL Health, HO Housing, HU Humanities, ISS Income Security and Social Services, IS Information and Statistics, LJL Law/Justice/Legal Services, NR Natural Resources, RA Recovery Act, RD Regional Development, ST Science and Technology, T Transportation, O Other. Any code matches (OR). Use `facets` for the live list. |
| `funding_instruments` | array<string> | No | G Grant, CA Cooperative Agreement, PC Procurement Contract, O Other. |
| `opportunity_number` | string | No | Exact-ish funding opportunity number filter (source oppNum). |
| `page_size` | number | No | Page size. |
| `published_from` | string | No | Earliest posted date (inclusive), YYYY-MM-DD. The source has no date filter, so a window forces posted_desc sort and scans up to 5 upstream pages (500 records) per call, resuming via next_cursor. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `published_to` | string | No | Latest posted date (inclusive), YYYY-MM-DD. Must not be earlier than published_from. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `query` | string | No | Keyword(s) matched by Grants.gov full-text search over title, number, description and agency. Separate words are matched with OR (`community solar` returns every notice mentioning either word); wrap a multi-word concept in double quotes (`"community solar"`) for an exact-phrase match. A multi-term query adds a warning saying so. Empty = browse. |
| `sort` | string | No | Ordering. A publication-date window requires posted_desc. |
| `statuses` | array<string> | No | Normalized status. posted = open for applications (source `posted`); forecast = planned, not yet open (source `forecasted`); closed = deadline passed, still listed (source `closed`); archived = removed from the public search after its archive date (source `archived`). Default posted+forecast; add closed/archived explicitly. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "next_cursor": "v1.20.9c5fc3f58feda1a2",
  "operation": "search",
  "page_size": 20,
  "records": [
    {
      "agency": {
        "id": "DOS-PHL",
        "name": "U.S. Mission to the Philippines"
      },
      "assistance_listing_numbers": [
        "19.022"
      ],
      "attachments": [],
      "award_ceiling": null,
      "award_floor": null,
      "close_date": "2027-02-01",
      "close_date_explanation": null,
      "cost_sharing_required": null,
      "currency": null,
      "detail_level": "summary",
      "document_type": "synopsis",
      "eligible_applicant_codes": [],
      "eligible_applicants": [],
      "estimated_total_funding": null,
      "funding_categories": [],
      "funding_category_codes": [],
      "opportunity_id": "364480",
      "opportunity_number": "OFOP0004052",
      "posted_at": "2026-12-28",
      "source_status": "posted",
      "source_url": "https://www.grants.gov/search-results-detail/364480",
      "status": "posted",
      "title": "Philippines English Access Scholarship Program: Academic English for University Readiness, 2027-2028"
    }
  ],
  "retrieved_at": "2026-12-28T06:03:07Z",
  "schema_version": "1.0.0",
  "sort": "posted_desc",
  "source_updated_at": null,
  "statuses": [
    "posted"
  ],
  "total_hits": 1352,
  "upstream_requests": 1,
  "warnings": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].opportunity_id` | Unique Grants.gov internal identifier for the funding opportunity. |
| `records[].opportunity_number` | Agency-assigned announcement code or solicitation number. |
| `records[].title` | Official title of the grant or cooperative agreement. |
| `records[].agency.name` | Full name of the federal office or sub-agency issuing the notice. |
| `records[].posted_at` | Date the notice was published on Grants.gov, formatted as YYYY-MM-DD. |
| `records[].close_date` | Final application submission deadline date, formatted as YYYY-MM-DD. |
| `records[].assistance_listing_numbers[]` | Assistance Listing (CFDA) program codes linked to this opportunity, matching pattern NN.NNN. |
| `records[].status` | Normalized publication status of the notice, such as 'posted' or 'forecast'. |
| `total_hits` | Total count of records matching the search criteria across all pages. |
| `next_cursor` | Opaque pagination string to pass into the cursor parameter for the next page of results. |

### Notes

- Multi-word queries use OR logic across title, number, description, and agency; wrap words in double quotes to require an exact phrase match.
- Pagination uses the cursor parameter populated with next_cursor, which is valid only with identical filter parameters up to a depth of 10,000 records.
- Setting expand to true returns full opportunity details instead of summaries, but restricts page_size to a maximum of 20; full records can also be fetched individually via [grants/detail](detail.md).
- Agency, eligibility, and funding category filter codes can be browsed using [grants/facets](facets.md).
- Data comes from Grants.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/grants/search.json`](../../../catalog/models/grants/search.json) · Store page: https://www.sandbase.ai/model/grants/search
