# U.S. National Science Foundation Opportunities List API: pricing, parameters and code examples

`nsf/opportunities-list` · data API · U.S. National Science Foundation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/u-s-national-science-foundation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nsf%2Fopportunities-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collect every current program and DCL with deadlines, limits and award information.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fopportunities-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nsf%2Fopportunities-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nsf/opportunities-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nsf/opportunities-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nsf/opportunities-list", {});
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
	result, err := c.Run(ctx, "nsf/opportunities-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nsf/opportunities-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | next_cursor from the previous page; pins the publication (segment totalCount or sitemap landing-set hash). publication_changed when the source moved on.  |
| `page_size` | number |  | Landing pages fetched per call (80-105 KB each). Default 10.  |

## Details

This API returns paginated records of National Science Foundation (NSF) funding opportunity landing pages, including programs and Dear Colleague Letters. It provides deadlines, award estimates, organizational limits, and official solicitation URLs. Requests accept an optional pagination cursor and a custom page size.

### Use cases

- Monitor active NSF programs and Dear Colleague Letters for upcoming submission deadlines.
- Extract organizational submission caps and eligibility constraints across federal funding opportunities.
- Index Notice of Funding Opportunity (NOFO) IDs and solicitation URLs for grant matching workflows.
- Track modifications and publication changes across the entire NSF funding catalog over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nsf/opportunities-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page; pins the publication (segment totalCount or sitemap landing-set hash). publication_changed when the source moved on. |
| `page_size` | number | No | Landing pages fetched per call (80-105 KB each). Default 10. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "e5b980b46dc29b33edc241fb6e48631e7cb6d719adafa1756dd18af6e08e96bc",
  "count": 10,
  "next_cursor": "v1:e5b980b46dc29b33edc241fb6e48631e7cb6d719adafa1756dd18af6e08e96bc:10:3,4,6:8",
  "offset": 0,
  "publication_id": "opportunities@e5b980b46dc29b33",
  "records": [
    {
      "additional_eligibility_info": null,
      "award_information": "in FY2023, subject to the availability of funds.",
      "dcl_date": null,
      "due_by_time": "Due by 5pm submitting organization's local time",
      "due_dates": [
        {
          "accepted_anytime": false,
          "date": "2027-08-15",
          "date_end": "2027-10-15",
          "date_text": "August 15 2027 - October 15, 2027",
          "description": null,
          "recurrence": "August 15 - October 15, Annually Thereafter",
          "type": "Full proposal"
        }
      ],
      "estimated_number_of_awards": "8 to 9",
      "estimated_number_of_awards_description": null,
      "kind": "program",
      "last_updated": "2026-10-05",
      "limit_per_organization": 0,
      "limit_per_organization_description": "There is no limit on the number of candidates or fellows that an organization may host.",
      "nofo_id": "nsf22-621",
      "nofo_number": "NSF 22-621",
      "organization_type_restricted": true,
      "organizations": [
        {
          "name": "Directorate for Mathematical and Physical Sciences (MPS)",
          "url": "https://www.nsf.gov/mps"
        }
      ],
      "pims_id": "5291",
      "prog_ele_code": "160900",
      "publication_date": "2022-07-26",
      "publication_id": "opportunities@e5b980b46dc29b33",
      "retrieved_at": "2026-12-28T15:58:24Z",
      "short_description": null,
      "sitemap_lastmod": "2026-10-05T13:15:06-04:00",
      "slug": "aapf-nsf-astronomy-astrophysics-postdoctoral-fellowships",
      "solicitation_url": "https://www.nsf.gov/funding/opportunities/aapf-nsf-astronomy-astrophysics-postdoctoral-fellowships/nsf22-621/solicitation",
      "source_record_id": "aapf-nsf-astronomy-astrophysics-postdoctoral-fellowships",
      "source_url": "https://www.nsf.gov/funding/opportunities/aapf-nsf-astronomy-astrophysics-postdoctoral-fellowships",
      "synopsis": "NSF Astronomy and Astrophysics Postdoctoral Fellowships provide an opportunity for highly qualified, recent doctoral scientists to carry out an integrated pr...",
      "title": "NSF Astronomy and Astrophysics Postdoctoral Fellowships (AAPF)"
    }
  ],
  "retrieved_at": "2026-12-28T15:58:24Z",
  "sitemap_pages": [
    3
  ],
  "total_count": 422,
  "upstream_requests": 19
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].slug` | Unique URL identifier for the funding opportunity landing page on the NSF site. |
| `records[].title` | Full title of the funding program or Dear Colleague Letter. |
| `records[].nofo_number` | Official Notice of Funding Opportunity identifier assigned by NSF, such as 'NSF 22-621'. |
| `records[].kind` | Category of the funding entry, such as 'program'. |
| `records[].due_dates[].date` | Specific deadline date formatted as YYYY-MM-DD. |
| `records[].due_dates[].recurrence` | Text describing recurring annual or periodic submission deadlines. |
| `records[].limit_per_organization` | Numeric maximum on the number of proposals or candidates an organization can submit, or null if unrestricted. |
| `records[].organizations[].name` | Name of the NSF directorate or division administering the funding opportunity. |
| `next_cursor` | Opaque cursor string used in the next request to fetch the subsequent page of opportunities. |
| `total_count` | Total number of funding opportunity landing pages available in the indexed collection. |

### Notes

- Pagination is stateful: passing `next_cursor` pins the underlying dataset hash, and the API returns `publication_changed` if the source catalog updates between calls.
- The `page_size` parameter defaults to 10 and controls how many landing pages are retrieved per request.
- To retrieve full solicitation details for a specific opportunity using its slug, query [nsf/opportunities-get](opportunities-get.md).
- Data comes from U.S. National Science Foundation and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nsf/opportunities-list.json`](../../../catalog/models/nsf/opportunities-list.json) · Store page: https://www.sandbase.ai/model/nsf/opportunities-list
