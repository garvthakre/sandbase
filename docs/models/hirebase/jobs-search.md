# Hirebase Jobs Search API: pricing, parameters and code examples

`hirebase/jobs-search` · data API · Hirebase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hirebase.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hirebase%2Fjobs-search#inspect)

**Price:** variable (reference: $0.4) · **Modes:** sync

Use to see which companies are hiring for a role right now, a hiring signal for sales prospecting and recruiting: each job carries the company's website (company_link) and LinkedIn page (company_data.linkedin_link).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.4)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fjobs-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fjobs-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hirebase/jobs-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hirebase/jobs-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hirebase/jobs-search", {});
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
	result, err := c.Run(ctx, "hirebase/jobs-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hirebase/jobs-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `yoe` | object |  | Years of experience, {"min": 2, "max": 5}.  |
| `page` | number |  | Page number, from 1.  |
| `visa` | boolean |  | true for jobs that sponsor a visa.  |
| `limit` | number |  | Jobs per page, 1 to 100. Defaults to 10. Each job returned costs 2 credits.  |
| `salary` | object |  | Annual salary bounds, {"min": 100000, "max": 200000}.  |
| `sort_by` | string |  | Sort order of results.  |
| `currency` | string |  | Salary currency, such as USD.  |
| `days_ago` | number |  | Jobs posted within this many days. Set it only when the user asks for recent postings; it leaves out every older live job.  |
| `industry` | array |  | Hirebase industries, such as Tech, Software & IT Services, Healthcare or Finance. Only Hirebase's own industry names are accepted; another value is refused with the full list.  |
| `keywords` | array |  | Filters to jobs mentioning these words (any of them) in the description, skills, technologies or benefits, such as Python or kubernetes.  |
| `job_types` | array |  | Full Time, Part Time, Contract / Temporary and/or Internship.  |
| `experience` | array |  | Years of experience the posting asks for, as bands: Entry is 0 to 2 years, Mid 2 to 5. Not the job's level.  |
| `job_titles` | array |  | Jobs whose title matches any of these. Keep each to the role itself, 1 to 3 words such as Data Engineer: every word must appear in the job's title, so skills, tools and places go in keywords or the location filters.  |
| `company_name` | string |  | Jobs at this company name. A name can miss other spellings of the company, so prefer company_domain when you know the domain.  |
| `company_slug` | array |  | Jobs at any of these Hirebase company slugs, from companies/search.  |
| `job_category` | array |  | Hirebase job categories, such as Engineering Jobs, Software Engineer Jobs or Sales Jobs. Only Hirebase's own category names are accepted; another value is refused with the full list.  |
| `sub_industry` | array |  | Hirebase sub-industries, such as Fintech.  |
| `company_sizes` | array |  | Hiring company headcount buckets; pass several to combine ranges.  |
| `funding_types` | array |  | Latest funding rounds, such as Seed or Series A.  |
| `geo_locations` | array |  | Objects of {city, region, country}, such as [{"city": "Austin", "region": "Texas", "country": "United States"}]. Country-only entries are accepted. Plain-text locations are refused.  |
| `company_domain` | array |  | Jobs at any of these company domains, such as stripe.com. Prefer it over company_name: a domain matches the company however its name is written.  |
| `date_posted_to` | string |  | Jobs posted on or before this date, YYYY-MM-DD.  |
| `location_types` | array |  | Remote, Hybrid and/or In-Person. On-site jobs are In-Person.  |
| `company_keywords` | array |  | Jobs at companies described by any of these, such as fintech.  |
| `date_posted_from` | string |  | Jobs posted on or after this date, YYYY-MM-DD.  |
| `geofilter_params` | object |  | Geo radius: {"mode": "auto" \| "weak" \| "strict" \| "box", "radius": 25, "unit": "mi" \| "km"}.  |
| `technology_slugs` | array |  | Jobs that mention any of these technology slugs.  |
| `experience_levels` | array |  | The job's level, any of these, such as ["Entry-Level", "Junior / Associate"] for new grads. Matches each job's experience_level.  |
| `hide_recruiting_agencies` | boolean |  | true leaves out jobs posted by recruiting agencies.  |

## Details

Returns live job postings aggregated from company career sites along with structured company metadata and hiring totals. Accepts filters across job titles, keywords, locations, compensation ranges, seniority levels, and employer domains. Use this endpoint to identify currently open roles across industries or within specific companies.

### Use cases

- Detect hiring surges by domain or industry to identify sales prospecting opportunities.
- Source active technical or executive openings matching precise title and tool keywords.
- Track salary bands and equity offerings across competing employers.
- Aggregate remote or location-specific listings for career portals and job boards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hirebase/jobs-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_titles` | array<string> | No | Jobs whose title matches any of these. Keep each to the role itself, 1 to 3 words such as Data Engineer: every word must appear in the job's title, so skills, tools and places go in keywords or the location filters. |
| `keywords` | array<string> | No | Filters to jobs mentioning these words (any of them) in the description, skills, technologies or benefits, such as Python or kubernetes. |
| `company_keywords` | array<string> | No | Jobs at companies described by any of these, such as fintech. |
| `company_name` | string | No | Jobs at this company name. A name can miss other spellings of the company, so prefer company_domain when you know the domain. |
| `company_domain` | array<string> | No | Jobs at any of these company domains, such as stripe.com. Prefer it over company_name: a domain matches the company however its name is written. |
| `company_slug` | array<string> | No | Jobs at any of these Hirebase company slugs, from companies/search. |
| `location_types` | array<string> | No | Remote, Hybrid and/or In-Person. On-site jobs are In-Person. |
| `geo_locations` | array<string> | No | Objects of {city, region, country}, such as [{"city": "Austin", "region": "Texas", "country": "United States"}]. Country-only entries are accepted. Plain-text locations are refused. |
| `geofilter_params` | object | No | Geo radius: {"mode": "auto" / "weak" / "strict" / "box", "radius": 25, "unit": "mi" / "km"}. |
| `experience` | array<string> | No | Years of experience the posting asks for, as bands: Entry is 0 to 2 years, Mid 2 to 5. Not the job's level. |
| `experience_levels` | array<string> | No | The job's level, any of these, such as ["Entry-Level", "Junior / Associate"] for new grads. Matches each job's experience_level. |
| `yoe` | object | No | Years of experience, {"min": 2, "max": 5}. |
| `job_types` | array<string> | No | Full Time, Part Time, Contract / Temporary and/or Internship. |
| `job_category` | array<string> | No | Hirebase job categories, such as Engineering Jobs, Software Engineer Jobs or Sales Jobs. Only Hirebase's own category names are accepted; another value is refused with the full list. |
| `company_sizes` | array<string> | No | Hiring company headcount buckets; pass several to combine ranges. |
| `funding_types` | array<string> | No | Latest funding rounds, such as Seed or Series A. |
| `industry` | array<string> | No | Hirebase industries, such as Tech, Software & IT Services, Healthcare or Finance. Only Hirebase's own industry names are accepted; another value is refused with the full list. |
| `sub_industry` | array<string> | No | Hirebase sub-industries, such as Fintech. |
| `salary` | object | No | Annual salary bounds, {"min": 100000, "max": 200000}. |
| `currency` | string | No | Salary currency, such as USD. |
| `days_ago` | number | No | Jobs posted within this many days. Set it only when the user asks for recent postings; it leaves out every older live job. |
| `date_posted_from` | string | No | Jobs posted on or after this date, YYYY-MM-DD. |
| `date_posted_to` | string | No | Jobs posted on or before this date, YYYY-MM-DD. |
| `technology_slugs` | array<string> | No | Jobs that mention any of these technology slugs. |
| `visa` | boolean | No | true for jobs that sponsor a visa. |
| `hide_recruiting_agencies` | boolean | No | true leaves out jobs posted by recruiting agencies. |
| `sort_by` | string | No | Sort order of results. |
| `page` | number | No | Page number, from 1. |
| `limit` | number | No | Jobs per page, 1 to 100. Defaults to 10. Each job returned costs 2 credits. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "company_count": 1000,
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
      "coolness_score": 7.9,
      "date_posted": "2026-12-28",
      "description": "<h2>Role Overview</h2><p>Senior product designer on Apple's Developer Experience Human Interface Design team, which designs and ships tools that bring Apple'...",
      "detected_technologies": null,
      "education_level": "Bachelor's degree",
      "equity": {
        "amount": null,
        "amount_type": "unknown",
        "types": []
      },
      "experience_level": "Senior",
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
      "job_title_raw": "Sr Developer Tools Product Designer, Human Interface Design - PA&T",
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
      "md5_hash": "b95d659844f1a5fd183514e0e47efe03",
      "meta_completeness": false,
      "offers_equity": true,
      "platform_job_id": "200701863",
      "prestige_score": 7.5,
      "recruiter_agency": false
    }
  ],
  "keyword_fallback": null,
  "limit": 10,
  "next_cursor": "c1.eyJwIjoyLCJoIjoiY2E1MDJkZWMwNDUyM2NkYyIsInQiOjE3OTg0MzY2MDI2MTV9",
  "page": 1,
  "title_fallback": null,
  "total_count": 9615875,
  "total_pages": 961588
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company_count` | Total number of unique companies matching the search criteria across the full result set. |
| `jobs[]._id` | Unique internal identifier for the job posting record. |
| `jobs[].application_link` | Direct URL to apply for the role on the company's applicant tracking system or career site. |
| `jobs[].company_data.linkedin_link` | Full URL to the hiring company's LinkedIn profile page. |
| `jobs[].date_posted` | Publication date of the job posting in YYYY-MM-DD format. |
| `jobs[].location_type` | Workplace arrangement for the role, such as Remote, Hybrid, or In-Person. |
| `jobs[].locations[].coordinates.coordinates` | Geographic coordinates for the job location formatted as [longitude, latitude]. |
| `jobs[].salary_annual.currency` | Three-letter currency code for the normalized annual compensation, such as USD. |
| `jobs[].yoe_range.min` | Minimum years of required professional experience extracted from the job posting. |

### Notes

- Keep each entry in `job_titles` to 1 to 3 words representing the core role; place specific tools and skills into `keywords`.
- To match postings by semantic meaning rather than exact filter keywords, query [hirebase/jobs-neural-search](jobs-neural-search.md).
- Filter by `company_domain` rather than `company_name` to reliably capture postings across naming variations and subsidiaries.
- When target titles yield no direct matches, the response includes `title_fallback` and `note` fields beside `jobs` to provide close alternatives.
- Data comes from Hirebase and is returned as the source publishes it.

### Pricing

$0.4 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hirebase/jobs-search.json`](../../../catalog/models/hirebase/jobs-search.json) · Store page: https://www.sandbase.ai/model/hirebase/jobs-search
