# Hirebase Companies Get API: pricing, parameters and code examples

`hirebase/companies-get` · data API · Hirebase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hirebase.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hirebase%2Fcompanies-get#inspect)

**Price:** variable (reference: $0.008) · **Modes:** sync

One company's profile from its Hirebase slug: size, industries, headquarters, funding, culture and services.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.008)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fcompanies-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fcompanies-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hirebase/companies-get", "company_slug": "google"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hirebase/companies-get', {'company_slug': 'google'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hirebase/companies-get", {
  "company_slug": "google"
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
	result, err := c.Run(ctx, "hirebase/companies-get", sandbase.Params{
		"company_slug": "google",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hirebase/companies-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `company_slug` | string | yes | Hirebase company slug, from companies/search.  |

## Details

Returns a company profile and a sample of its active job listings using a unique identifier. The endpoint requires a single company slug, which can be retrieved from the search API.

### Use cases

- Displaying company metadata such as headquarter coordinates, employee size, and industry classifications on an employer detail page.
- Evaluating an organization's tech stack and active open roles alongside its corporate profile.
- Retrieving public stock ticker data and corporate parent entity relationships for business intelligence records.
- Checking whether an organization is flagged as an agency, enterprise, or recruiting firm.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hirebase/companies-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_slug": "google"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company_slug` | string | Yes | Hirebase company slug, from companies/search. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "company": {
    "aliases": [
      "Alphabet"
    ],
    "clout": 7.63,
    "company_link": "google.com",
    "company_logo": "https://logos.hirebase.org/3f55e9ee-4df5-447a-be4e-cc52b3d9b422/google-320x320-q95.jpg",
    "company_name": "Google",
    "company_slug": "google",
    "culture_summary": "Google promotes a collaborative, curiosity‑driven culture that values diversity, inclusion, and solving big problems for everyone.",
    "description_summary": "Google is a global technology leader that builds products and services across search, advertising, mobile, cloud, AI, and hardware. Its core offerings includ...",
    "founded": null,
    "funding_info": null,
    "headquarters": {
      "address": "Mountain View, Santa Clara County, California, United States",
      "bbox": [
        37.3542156
      ],
      "city": "Mountain View",
      "coordinates": {
        "coordinates": [
          -122.0832101
        ],
        "type": "Point"
      },
      "country": "United States",
      "region": "California"
    },
    "industries": [
      "Tech, Software & IT Services"
    ],
    "is_3rd_party_agency": false,
    "is_recruiting_agency": false,
    "job_board": null,
    "linkedin_link": "https://www.linkedin.com/company/google",
    "mean_opinion_score": 10,
    "parent_company": "Alphabet",
    "services": [
      "Search"
    ],
    "size_range": {
      "max": null,
      "min": 10001
    },
    "stock_info": {
      "index": "NASDAQ",
      "stock_type": "Public",
      "symbol": "GOOGL"
    },
    "subindustries": [
      "Software Development & Engineering"
    ],
    "subsidiaries": null,
    "type": "Enterprise"
  },
  "jobs": [
    {
      "_id": "6b2d22bb7e7ba95db35eee82",
      "application_link": "https://www.google.com/about/careers/applications/jobs/results/132961163699724998",
      "benefits_score": 4.4,
      "company_data": {
        "description_summary": "Google is a global technology leader that builds products and services across search, advertising, mobile, cloud, AI, and hardware. Its core offerings includ...",
        "industries": [
          "Tech, Software & IT Services"
        ],
        "is_3rd_party_agency": false,
        "is_recruiting_agency": false,
        "linkedin_link": "https://www.linkedin.com/company/google",
        "services": [
          "Search"
        ],
        "size_range": {
          "max": null,
          "min": 10001
        },
        "subindustries": [
          "Software Development & Engineering"
        ],
        "type": "Enterprise"
      },
      "company_link": "google.com",
      "company_logo": "https://logos.hirebase.org/3f55e9ee-4df5-447a-be4e-cc52b3d9b422/google-320x320-q95.jpg",
      "company_name": "Google",
      "company_slug": "google",
      "compensation_value_score": 5.4,
      "coolness_score": 5.1,
      "date_posted": "2026-12-24",
      "description": "<h2>Role Overview</h2><p>Electrical Facilities Engineer on Google's Data Center team in Singapore, part of the AI and Infrastructure team. The team designs a...",
      "description_raw": "<h3>Minimum qualifications:</h3><ul> <li>Associate's degree, trade school certification, or other certified training in a related technical field, or equival...",
      "education_level": "Associate degree",
      "equity": null,
      "experience_level": "Mid-Level",
      "first_ingested": "2026-12-24T13:48:43.767000",
      "flexibility_score": 4,
      "growth_score": 5.2,
      "impact_autonomy_score": 5.7,
      "job_board": "google",
      "job_board_link": "https://careers.google.com",
      "job_categories": [
        "Other"
      ],
      "job_slug": "electrical-facilities-engineer-data-center-operations-b34857f4",
      "job_title": "Electrical Facilities Engineer, Data Center Operations",
      "job_title_raw": "Electrical Facilities Engineer, Data Center Operations",
      "job_type": "Full Time",
      "language": "en",
      "listing_fp": "d00c10728b495fda843efd9472c30f08",
      "location_raw": "Singapore",
      "location_type": "In-Person",
      "locations": [
        {
          "address": "Singapore",
          "bbox": [
            1.1265744
          ],
          "city": "Singapore",
          "coordinates": {
            "coordinates": [
              103.8519072
            ],
            "type": "Point"
          },
          "country": "Singapore",
          "region": null
        }
      ],
      "md5_hash": "641201c3217b493572363ff07bf5632e",
      "meta_completeness": false,
      "meta_targetability": 0.7333333333333333,
      "novelty_score": 3.3,
      "offers_equity": false,
      "platform_job_id": "132961163699724998",
      "prestige_score": 5.3,
      "recruiter_agency": false
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company.company_slug` | The unique identifier string for the company used across Hirebase endpoints. |
| `company.headquarters.coordinates.coordinates` | GeoJSON coordinate array containing longitude followed by latitude for the company's main office. |
| `company.size_range` | Object defining the minimum and maximum employee counts for the company. |
| `company.stock_info` | Object reporting the market index, stock classification, and equity ticker symbol for publicly traded companies. |
| `company.culture_summary` | A short summary describing the company's working environment and core organizational values. |
| `jobs[]._id` | Unique 24-character hexadecimal identifier for the listed job posting. |
| `jobs[].technologies_tracked[]` | List of technology entities identified in the job text, including detection confidence scores, section locations, and character offset indices. |
| `jobs[].locations[].coordinates.coordinates` | GeoJSON coordinate pair [longitude, latitude] indicating where the job position is based. |
| `jobs[].yoe_range` | Object specifying the minimum and maximum years of experience required for the role. |

### Notes

- The required `company_slug` parameter can be discovered by querying [hirebase/companies-search](companies-search.md).
- The `jobs` array contains only a preview sample of openings; retrieve full, paginated listings through [hirebase/companies-jobs](companies-jobs.md).
- Fields such as `founded`, `funding_info`, and `subsidiaries` return `null` when data is unavailable or not applicable.
- Data comes from Hirebase and is returned as the source publishes it.

### Pricing

$0.008 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hirebase/companies-get.json`](../../../catalog/models/hirebase/companies-get.json) · Store page: https://www.sandbase.ai/model/hirebase/companies-get
