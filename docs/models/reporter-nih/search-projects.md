# NIH RePORTER Search Projects API: pricing, parameters and code examples

`reporter-nih/search-projects` · data API · NIH RePORTER · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-reporter.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=reporter-nih%2Fsearch-projects#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find NIH grants for a topic, a researcher or an institution; get appl_id for project and core_project_num for publications.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Fsearch-projects#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=reporter-nih%2Fsearch-projects#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "reporter-nih/search-projects", "fiscal_years": [2024], "limit": 10, "pi_name": "Seung K Kim"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('reporter-nih/search-projects', {'fiscal_years': [2024], 'limit': 10, 'pi_name': 'Seung K Kim'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("reporter-nih/search-projects", {
  "fiscal_years": [
    2024
  ],
  "limit": 10,
  "pi_name": "Seung K Kim"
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
	result, err := c.Run(ctx, "reporter-nih/search-projects", sandbase.Params{
		"fiscal_years": []any{2024},
		"limit": 10,
		"pi_name": "Seung K Kim",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/reporter-nih/search-projects` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | Sort.  |
| `text` | string |  | Words searched in project titles, abstracts and RCDC terms. All words must match by default; wrap a phrase in double quotes for an exact match.  |
| `limit` | number |  | Projects per page (RePORTER allows at most 500).  |
| `offset` | number |  | Rows to skip; pass next_offset from the previous page with the same criteria. RePORTER pages no further than offset 14,999.  |
| `pi_name` | string |  | Principal investigator name, partial match on any name part, e.g. "Seung K Kim" or "Attardi".  |
| `agencies` | array |  | Administering or funding institute/agency abbreviations, e.g. ["NCI", "NIGMS", "AHRQ"].  |
| `org_name` | string |  | Funded organization name; RePORTER matches it as a prefix/wildcard ("Stanford" also matches "Stanford Research Institute") unless org_name_exact is true.  |
| `date_added` | object |  | Only records added to RePORTER in this date range.  |
| `org_states` | array |  | Organization state or territory codes, e.g. ["CA", "MA"].  |
| `sort_order` | string |  | Applies to every sort except relevance.  |
| `text_fields` | array |  | Limit the text search to these fields (default all three). Requires text.  |
| `fiscal_years` | array |  | Federal fiscal years of the award records, e.g. [2024, 2025].  |
| `pi_profile_id` | number |  | RePORTER PI profile id from a previous result: every project of exactly that investigator.  |
| `text_operator` | string |  | How text words combine: and (all words), or (any word), advanced (RePORTER boolean syntax). Requires text.  |
| `activity_codes` | array |  | NIH activity codes, e.g. ["R01", "R21", "P01"].  |
| `org_name_exact` | boolean |  | Match org_name exactly as RePORTER spells it, e.g. "STANFORD UNIVERSITY". Requires org_name.  |
| `award_notice_date` | object |  | Only records whose notice of award is dated in this range.  |
| `exclude_subprojects` | boolean |  | Drop the component subprojects of multi-project awards (P01, U54, ...) and keep their parent records.  |
| `opportunity_numbers` | array |  | Funding opportunity numbers (NOFO), e.g. ["PAR-21-250"]: every award made under them, all fiscal years. Join key to grants-gov.  |

## Details

This endpoint searches NIH-funded research projects matching keywords, researchers, institutions, fiscal years, or award metadata. It accepts filter parameters via a POST request body, including text query configurations, agency codes, and date ranges. Responses return a paginated list of project-year award records containing award amounts, administering institutes, principal investigator details, and cross-reference identifiers.

### Use cases

- Find all NIH research grants awarded to a specific investigator using their name or PI profile ID.
- Retrieve annual funding amounts and active project identifiers for a target university or research organization.
- Identify active grants funded under a specific Notice of Funding Opportunity (NOFO) number.
- Search biomedical research awards by keyword across project titles, abstracts, and RCDC terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/reporter-nih/search-projects" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fiscal_years": [2024], "limit": 10, "pi_name": "Seung K Kim"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `activity_codes` | array<string> | No | NIH activity codes, e.g. ["R01", "R21", "P01"]. |
| `agencies` | array<string> | No | Administering or funding institute/agency abbreviations, e.g. ["NCI", "NIGMS", "AHRQ"]. |
| `award_notice_date` | object | No | Only records whose notice of award is dated in this range. |
| `date_added` | object | No | Only records added to RePORTER in this date range. |
| `exclude_subprojects` | boolean | No | Drop the component subprojects of multi-project awards (P01, U54, ...) and keep their parent records. |
| `fiscal_years` | array<number> | No | Federal fiscal years of the award records, e.g. [2024, 2025]. |
| `limit` | number | No | Projects per page (RePORTER allows at most 500). |
| `offset` | number | No | Rows to skip; pass next_offset from the previous page with the same criteria. RePORTER pages no further than offset 14,999. |
| `opportunity_numbers` | array<string> | No | Funding opportunity numbers (NOFO), e.g. ["PAR-21-250"]: every award made under them, all fiscal years. Join key to grants-gov. |
| `org_name` | string | No | Funded organization name; RePORTER matches it as a prefix/wildcard ("Stanford" also matches "Stanford Research Institute") unless org_name_exact is true. |
| `org_name_exact` | boolean | No | Match org_name exactly as RePORTER spells it, e.g. "STANFORD UNIVERSITY". Requires org_name. |
| `org_states` | array<string> | No | Organization state or territory codes, e.g. ["CA", "MA"]. |
| `pi_name` | string | No | Principal investigator name, partial match on any name part, e.g. "Seung K Kim" or "Attardi". |
| `pi_profile_id` | number | No | RePORTER PI profile id from a previous result: every project of exactly that investigator. |
| `sort` | string | No | Sort. |
| `sort_order` | string | No | Applies to every sort except relevance. |
| `text` | string | No | Words searched in project titles, abstracts and RCDC terms. All words must match by default; wrap a phrase in double quotes for an exact match. |
| `text_fields` | array<string> | No | Limit the text search to these fields (default all three). Requires text. |
| `text_operator` | string | No | How text words combine: and (all words), or (any word), advanced (RePORTER boolean syntax). Requires text. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 10,
  "next_offset": 10,
  "observed_at_ms": 1798476646595,
  "offset": 0,
  "projects": [
    {
      "activity_code": "P30",
      "agency": {
        "abbreviation": "NIDDK",
        "code": "DK",
        "name": "National Institute of Diabetes and Digestive and Kidney Diseases"
      },
      "appl_id": 10889124,
      "award_amount": 1967401,
      "award_notice_date": "2024-06-25",
      "contact_pi_name": "KIM, SEUNG K",
      "core_project_num": "P30DK116074",
      "fiscal_year": 2024,
      "funding_mechanism": "Research Centers",
      "is_active": false,
      "organization": {
        "city": "STANFORD",
        "country": "UNITED STATES",
        "department": "INTERNAL MEDICINE/MEDICINE",
        "name": "STANFORD UNIVERSITY",
        "state": "CA",
        "uei": "HJD6G4D6TJY5"
      },
      "principal_investigators": [
        {
          "first_name": "Seung",
          "full_name": "Seung K Kim",
          "is_contact_pi": true,
          "last_name": "Kim",
          "middle_name": "K",
          "profile_id": 1927492,
          "title": "PROFESSOR"
        }
      ],
      "project_end_date": "2027-06-30",
      "project_num": "5P30DK116074-08",
      "project_start_date": "2017-09-15",
      "subproject_id": null,
      "title": "Stanford Diabetes Research Center",
      "url": "https://reporter.nih.gov/project-details/10889124"
    }
  ],
  "search_url": "https://reporter.nih.gov/search/AYbw0tBxC06UjxtIZSU35w/projects",
  "total": 13
}
```

### Response fields

| Field | Meaning |
|---|---|
| `projects[].appl_id` | The unique NIH application identification integer for the specific award year. |
| `projects[].core_project_num` | The base award identifier across budget years, used to link multi-year grants and publications. |
| `projects[].award_amount` | The funding amount awarded for the specified fiscal year in US dollars. |
| `projects[].award_notice_date` | The issuance date of the notice of grant award in YYYY-MM-DD format. |
| `projects[].agency.abbreviation` | The standard abbreviation of the administering NIH institute or center, such as NIDDK or NIDCR. |
| `projects[].organization.uei` | The 12-character Unique Entity Identifier of the recipient institution. |
| `projects[].principal_investigators[].profile_id` | The unique RePORTER person profile integer for the investigator. |
| `projects[].principal_investigators[].is_contact_pi` | A boolean indicating whether this researcher serves as the primary contact PI for the award. |
| `total` | The total number of project-year records matching the query criteria across all pages. |
| `next_offset` | The integer offset to provide in subsequent requests to retrieve the next page of results. |

### Notes

- Pagination supports up to 500 rows per request via `limit`, but the `offset` parameter cannot exceed 14,999.
- Text search defaults to requiring all provided words across titles, abstracts, and terms, but can be refined using `text_fields` and `text_operator`.
- Use the returned `appl_id` to retrieve full single-award details via [reporter-nih/project](project.md) or `core_project_num` to fetch linked research outputs via [reporter-nih/publications](publications.md).
- Data comes from NIH RePORTER and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/reporter-nih/search-projects.json`](../../../catalog/models/reporter-nih/search-projects.json) · Store page: https://www.sandbase.ai/model/reporter-nih/search-projects
