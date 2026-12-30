# U.S. National Science Foundation Opportunities Get API: pricing, parameters and code examples

`nsf/opportunities-get` · data API · U.S. National Science Foundation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-national-science-foundation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nsf%2Fopportunities-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get metadata, deadlines, and solicitation eligibility requirements for a single NSF funding opportunity using its slug or URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fopportunities-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fopportunities-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nsf/opportunities-get", "slug": "s-stem-nsf-scholarships-science-technology-engineering-mathematics"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nsf/opportunities-get', {'slug': 's-stem-nsf-scholarships-science-technology-engineering-mathematics'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nsf/opportunities-get", {
  "slug": "s-stem-nsf-scholarships-science-technology-engineering-mathematics"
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
	result, err := c.Run(ctx, "nsf/opportunities-get", sandbase.Params{
		"slug": "s-stem-nsf-scholarships-science-technology-engineering-mathematics",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nsf/opportunities-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Landing-page slug (last path segment of https://www.nsf.gov/funding/opportunities/{slug}) or that URL.  |
| `include_solicitation` | boolean |  | Also fetch and parse the current solicitation page. Default true.  |

## Details

This API retrieves metadata for a single U.S. National Science Foundation (NSF) funding opportunity or Dear Colleague Letter by its slug. It returns landing page details, such as NOFO identifiers, due dates, program element codes, and managing directorates, merged with parsed solicitation requirements like eligibility limits, estimated award counts, and anticipated funding amounts. Requests require an opportunity slug or URL and optionally accept a flag to exclude solicitation page parsing.

### Use cases

- Display current submission deadlines and recurring due dates for a specific NSF funding program.
- Verify institutional submission caps and PI eligibility limits before preparing a grant proposal.
- Map an NSF opportunity slug to internal program element codes and ALN/CFDA identifiers.
- Monitor active solicitation revisions and track replaced NOFO document numbers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nsf/opportunities-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "s-stem-nsf-scholarships-science-technology-engineering-mathematics"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `include_solicitation` | boolean | No | Also fetch and parse the current solicitation page. Default true. |
| `slug` | string | Yes | Landing-page slug (last path segment of https://www.nsf.gov/funding/opportunities/{slug}) or that URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "additional_eligibility_info": "There is additional eligibility information. Please see solicitation for details.",
  "award_information": "Awards for Track 1 (Institutional Capacity Building) projects may not exceed $2,000,000 total for a maximum duration of 6 years.\nAwards for Track 2 (Implemen...",
  "dcl_date": null,
  "due_by_time": "Due by 5pm submitting organization's local time",
  "due_dates": [
    {
      "accepted_anytime": false,
      "date": "2027-03-02",
      "date_end": null,
      "date_text": "March 2 2027",
      "description": null,
      "recurrence": "First Tuesday in March, Annually Thereafter",
      "type": "Full proposal"
    }
  ],
  "estimated_number_of_awards": "40 to 60",
  "estimated_number_of_awards_description": "subject to availability of funds.",
  "kind": "program",
  "last_updated": "2026-10-07",
  "limit_per_organization": 2,
  "limit_per_organization_description": "For a given S-STEM deadline, an institution may submit up to two proposals in which it will be directly involved in providing scholarships. Multiple proposal...",
  "nofo_id": "nsf25-514",
  "nofo_number": "NSF 25-514",
  "organization_type_restricted": true,
  "organizations": [
    {
      "name": "Directorate for STEM Education (EDU)",
      "url": "https://www.nsf.gov/edu"
    }
  ],
  "pims_id": "5257",
  "prog_ele_code": "153600",
  "publication_date": "2024-12-02",
  "publication_id": "opportunities/s-stem-nsf-scholarships-science-technology-engineering-mathematics@2026-10-07",
  "retrieved_at": "2026-12-28T15:58:23Z",
  "short_description": null,
  "sitemap_lastmod": null,
  "slug": "s-stem-nsf-scholarships-science-technology-engineering-mathematics",
  "solicitation": {
    "anticipated_funding_amount": "$80,000,000 to $120,000,000",
    "anticipated_type_of_award": "Standard Grant or Continuing Grant",
    "cfda_numbers": [
      {
        "name": "STEM Education",
        "number": "47.076"
      }
    ],
    "cost_sharing": null,
    "due_by_time_text": "due by 5 p.m. submitting organization's local time",
    "estimated_number_of_awards": "40 to 60 subject to availability of funds.",
    "full_proposal_deadline_dates": [
      "2025-03-04"
    ],
    "full_proposal_deadlines": [
      "March 04, 2025"
    ],
    "last_updated": "2026-10-07",
    "letters_of_intent": "Not required",
    "limit_per_organization": "2",
    "limit_per_organization_details": "For a given S-STEM deadline, an institution may submit up to two proposals in which it will be directly involved in providing scholarships. Multiple proposal...",
    "limit_per_pi": "There are no restrictions or limits.",
    "limit_per_pi_details": null,
    "nofo_id": "nsf25-514",
    "nofo_number": "NSF 25-514",
    "posted": "2024-12-02",
    "preliminary_proposal": "Not required",
    "publication_date": "2024-12-02",
    "replaces": [
      "NSF 24-511"
    ],
    "retrieved_at": "2026-12-28T15:58:23Z",
    "source_record_id": "nsf25-514",
    "source_url": "https://www.nsf.gov/funding/opportunities/s-stem-nsf-scholarships-science-technology-engineering-mathematics/nsf25-514/solicitation",
    "title": "NSF Scholarships in Science, Technology, Engineering, and Mathematics Program (S-STEM)",
    "who_may_submit": "Proposals may only be submitted by the following:\nInstitutions of Higher Education (IHEs): Two- and four-year IHEs (including community colleges) accredited ..."
  },
  "solicitation_url": "https://www.nsf.gov/funding/opportunities/s-stem-nsf-scholarships-science-technology-engineering-mathematics/nsf25-514/solicitation",
  "source_record_id": "s-stem-nsf-scholarships-science-technology-engineering-mathematics",
  "source_url": "https://www.nsf.gov/funding/opportunities/s-stem-nsf-scholarships-science-technology-engineering-mathematics",
  "synopsis": "The main goal of the S-STEM program is to enable academically talented, low-income students to pursue successful careers in promising STEM fields. Ultimately...",
  "title": "NSF Scholarships in Science, Technology, Engineering, and Mathematics Program (S-STEM)",
  "upstream_requests": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `slug` | The unique URL slug identifying the funding opportunity landing page on nsf.gov. |
| `nofo_number` | The official Notice of Funding Opportunity identifier, formatted as 'NSF YY-NNN'. |
| `prog_ele_code` | The internal NSF program element code assigned to track awards under this opportunity. |
| `due_dates[]` | A list of upcoming deadline dates including the submission type, recurrence pattern, and accepted ISO-8601 date strings. |
| `organizations[]` | The NSF directorates or divisions responsible for managing the program, with corresponding names and URLs. |
| `limit_per_organization` | The maximum number of proposals a single institution can submit for a given deadline. |
| `solicitation.anticipated_funding_amount` | The total expected program funding range as text, typically represented in millions of USD. |
| `solicitation.cfda_numbers[]` | The Assistance Listing Number (formerly CFDA) and its associated program name. |
| `solicitation.who_may_submit` | A detailed text explanation defining institutional and organization-type eligibility requirements. |
| `solicitation.replaces[]` | Prior NSF publication and NOFO numbers superseded by the current solicitation. |

### Notes

- The `slug` parameter accepts either the terminal path segment (such as `s-stem-nsf-scholarships-science-technology-engineering-mathematics`) or the full NSF landing page URL.
- Set `include_solicitation` to `false` to retrieve only the top-level program landing page without parsing deeper solicitation text.
- To discover valid program slugs or browse recent opportunities across the agency, use [nsf/opportunities-list](opportunities-list.md).
- Data comes from U.S. National Science Foundation and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nsf/opportunities-get.json`](../../../catalog/models/nsf/opportunities-get.json) · Store page: https://www.sandbase.ai/model/nsf/opportunities-get
