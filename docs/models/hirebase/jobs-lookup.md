# Hirebase Jobs Lookup API: pricing, parameters and code examples

`hirebase/jobs-lookup` · data API · Hirebase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hirebase.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hirebase%2Fjobs-lookup#inspect)

**Price:** variable (reference: $0.4) · **Modes:** sync

Get the Hirebase records for job posting URLs you already have.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.4)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fjobs-lookup#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fjobs-lookup#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hirebase/jobs-lookup", "urls": ["https://jobs.apple.com/en-us/details/200701863/sr-developer-tools-product-designer-human-interface-design-pa-t?team=SFTWR"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hirebase/jobs-lookup', {'urls': ['https://jobs.apple.com/en-us/details/200701863/sr-developer-tools-product-designer-human-interface-design-pa-t?team=SFTWR']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hirebase/jobs-lookup", {
  "urls": [
    "https://jobs.apple.com/en-us/details/200701863/sr-developer-tools-product-designer-human-interface-design-pa-t?team=SFTWR"
  ]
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
	result, err := c.Run(ctx, "hirebase/jobs-lookup", sandbase.Params{
		"urls": []any{"https://jobs.apple.com/en-us/details/200701863/sr-developer-tools-product-designer-human-interface-design-pa-t?team=SFTWR"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hirebase/jobs-lookup` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `urls` | array | yes | 1 to 100 job posting URLs on an ATS or careers site, each at most 2,048 characters.  |

## Details

This endpoint retrieves full job records by matching external application and job posting URLs. It accepts an array of URLs and returns structured job details, mapping pairs, and a list of URLs that could not be matched to active postings.

### Use cases

- Enriching internally tracked job application URLs with structured compensation, requirements, and company data.
- Verifying if a tracked job posting is still active across employer career portals.
- Extracting standardized skills and tracked technologies from specific ATS links.
- Normalizing location and salary range data for job listings gathered from external sources.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hirebase/jobs-lookup" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"urls": ["https://jobs.apple.com/en-us/details/200701863/sr-developer-tools-product-designer-human-interface-design-pa-t?team=SFTWR"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `urls` | array<string> | Yes | 1 to 100 job posting URLs on an ATS or careers site, each at most 2,048 characters. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "jobs": [
    {
      "_id": "6b31e43b10ceeaadaa75e2ff",
      "application_link": "https://jobs.apple.com/en-us/details/200701863/sr-developer-tools-product-designer-human-interface-design-pa-t?team=SFTWR",
      "benefits": [
        "Discretionary employee stock programs"
      ],
      "benefits_score": 7.4,
      "company_data": {
        "description_summary": "Apple designs, manufactures, and markets a range of consumer electronics, software, and services, including the iPhone, iPad, Mac, Apple Watch, and iOS, macO...",
        "funding_info": {
          "last_funding_date": "2025-05-05T00:00:00",
          "total_funding": null,
          "type": "Post IPO debt"
        },
        "industries": [
          "Tech, Software & IT Services"
        ],
        "is_3rd_party_agency": false,
        "is_recruiting_agency": false,
        "linkedin_link": "https://www.linkedin.com/company/apple",
        "services": [
          "Innovative Product Development"
        ],
        "size_range": {
          "max": null,
          "min": 10001
        },
        "subindustries": [
          "Hardware & Equipment"
        ],
        "type": "Enterprise"
      },
      "company_link": "https://www.apple.com",
      "company_logo": "https://logos.hirebase.org/1ec2f348-38bb-46c7-81ef-5cc47b260933/apple-320x320-q95.jpg",
      "company_name": "Apple",
      "company_slug": "apple",
      "compensation_value_score": 7.9,
      "contact_email": null,
      "contact_phone": null,
      "coolness_score": 7.9,
      "date_posted": "2026-12-28",
      "description": "<h2>Role Overview</h2><p>Senior product designer on Apple's Developer Experience Human Interface Design team, which designs and ships tools that bring Apple'...",
      "description_raw": "Imagine what you could make at Apple. The Developer Experience Human Interface Design team conceptualizes, designs, and ships the tools that bring Apple’s pl...",
      "education_level": "Bachelor's degree",
      "equity": {
        "amount": null,
        "amount_type": "unknown",
        "types": []
      },
      "experience_level": "Senior",
      "expired": null,
      "first_ingested": "2026-12-28T04:23:22.023000",
      "flexibility_score": 5.6,
      "ghost_reasons": [],
      "ghost_score": 0,
      "growth_score": 7.5,
      "impact_autonomy_score": 8.3,
      "job_board": "apple",
      "job_board_link": "https://jobs.apple.com",
      "job_categories": [
        "Information Technology Jobs"
      ],
      "job_slug": "sr-developer-tools-product-designer-human-interface-design-pa-t-2fe12a9c",
      "job_title": "Sr Developer Tools Product Designer, Human Interface Design - PA&T",
      "job_title_en": null,
      "job_type": "Full Time",
      "language": "en",
      "location_raw": "Cupertino",
      "location_type": "In-Person",
      "locations": [
        {
          "address": "Cupertino, Santa Clara County, California, 95014, United States",
          "bbox": [
            37.2785379
          ],
          "city": "Cupertino",
          "coordinates": {
            "coordinates": [
              -122.0322895
            ],
            "type": "Point"
          },
          "country": "United States",
          "region": "California"
        }
      ],
      "meta_completeness": false,
      "meta_targetability": 0.9111111111111111,
      "offers_equity": true
    }
  ],
  "matches": [
    {
      "job_id": "6b31e43b10ceeaadaa75e2ff",
      "url": "https://jobs.apple.com/en-us/details/200701863/sr-developer-tools-product-designer-human-interface-design-pa-t?team=SFTWR"
    }
  ],
  "not_found": []
}
```

### Response fields

| Field | Meaning |
|---|---|
| `jobs[]._id` | Unique 24-character hexadecimal identifier for the job record. |
| `jobs[].application_link` | Direct URL used to apply for the position on the company's careers site or ATS. |
| `jobs[].salary_range` | Object containing the minimum and maximum compensation values, currency code, and payment period (e.g., yearly). |
| `jobs[].locations[].coordinates.coordinates` | Two-element array containing longitude and latitude as floating-point numbers in GeoJSON format. |
| `jobs[].technologies_tracked[].surface` | Raw text name of a detected technology extracted from the job description. |
| `jobs[].yoe_range` | Object defining the minimum and maximum years of experience required for the role. |
| `matches[].job_id` | The job identifier corresponding to the matched input URL. |
| `not_found` | Array of input URLs that did not match any active job postings in the database. |

### Notes

- Accepts between 1 and 100 job posting URLs per request, with each URL limited to 2,048 characters.
- URLs must point directly to employer career pages or applicant tracking systems (such as Greenhouse, Lever, Ashby, Workday, or LinkedIn) rather than third-party aggregators like Indeed or Glassdoor.
- If a URL returns in the not_found array, you can search for the posting using company domain and title via [hirebase/jobs-search](jobs-search.md).
- Data comes from Hirebase and is returned as the source publishes it.

### Pricing

$0.4 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hirebase/jobs-lookup.json`](../../../catalog/models/hirebase/jobs-lookup.json) · Store page: https://www.sandbase.ai/model/hirebase/jobs-lookup
