# Hirebase Insights Company API: pricing, parameters and code examples

`hirebase/insights-company` · data API · Hirebase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hirebase.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hirebase%2Finsights-company#inspect)

**Price:** variable (reference: $0.168) · **Modes:** sync

One company's hiring aggregates: salary percentiles, remote share, top roles and technologies across its jobs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.168)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Finsights-company#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Finsights-company#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hirebase/insights-company", "company_slug": "google"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hirebase/insights-company', {'company_slug': 'google'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hirebase/insights-company", {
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
	result, err := c.Run(ctx, "hirebase/insights-company", sandbase.Params{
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

Same call via the path form: `POST /v1/api/hirebase/insights-company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `yoe` | object |  | Years of experience, {"min": 2, "max": 5}.  |
| `visa` | boolean |  | true for jobs that sponsor a visa.  |
| `salary` | object |  | Annual salary bounds, {"min": 100000, "max": 200000}.  |
| `currency` | string |  | Salary currency, such as USD.  |
| `days_ago` | number |  | Jobs posted within this many days. Set it only when the user asks for recent postings; it leaves out every older live job.  |
| `industry` | array |  | Hirebase industries, such as Tech, Software & IT Services, Healthcare or Finance. Only Hirebase's own industry names are accepted; another value is refused with the full list.  |
| `keywords` | array |  | Filters to jobs mentioning these words (any of them) in the description, skills, technologies or benefits, such as Python or kubernetes.  |
| `job_types` | array |  | Full Time, Part Time, Contract / Temporary and/or Internship.  |
| `experience` | array |  | Years of experience the posting asks for, as bands: Entry is 0 to 2 years, Mid 2 to 5. Not the job's level.  |
| `job_titles` | array |  | Jobs whose title matches any of these. Keep each to the role itself, 1 to 3 words such as Data Engineer: every word must appear in the job's title, so skills, tools and places go in keywords or the location filters.  |
| `company_slug` | string | yes | Hirebase company slug, from companies/search.  |
| `job_category` | array |  | Hirebase job categories, such as Engineering Jobs, Software Engineer Jobs or Sales Jobs. Only Hirebase's own category names are accepted; another value is refused with the full list.  |
| `sub_industry` | array |  | Hirebase sub-industries, such as Fintech.  |
| `company_sizes` | array |  | Hiring company headcount buckets; pass several to combine ranges.  |
| `funding_types` | array |  | Latest funding rounds, such as Seed or Series A.  |
| `geo_locations` | array |  | Objects of {city, region, country}, such as [{"city": "Austin", "region": "Texas", "country": "United States"}]. Country-only entries are accepted. Plain-text locations are refused.  |
| `date_posted_to` | string |  | Jobs posted on or before this date, YYYY-MM-DD.  |
| `location_types` | array |  | Remote, Hybrid and/or In-Person. On-site jobs are In-Person.  |
| `date_posted_from` | string |  | Jobs posted on or after this date, YYYY-MM-DD.  |
| `geofilter_params` | object |  | Geo radius: {"mode": "auto" \| "weak" \| "strict" \| "box", "radius": 25, "unit": "mi" \| "km"}.  |
| `technology_slugs` | array |  | Jobs that mention any of these technology slugs.  |
| `experience_levels` | array |  | The job's level, any of these, such as ["Entry-Level", "Junior / Associate"] for new grads. Matches each job's experience_level.  |
| `hide_recruiting_agencies` | boolean |  | true leaves out jobs posted by recruiting agencies.  |

## Details

Returns aggregated hiring metrics for a single employer based on its active job listings matching optional filter criteria. It requires a company slug, which can be retrieved using [hirebase/companies-search](companies-search.md), and supports filtering by parameters such as job title, location, salary range, and posting date. The returned data covers salary percentiles, workplace arrangements, required skills, technologies, and experience breakdown.

### Use cases

- Benchmark compensation bands and salary percentiles for specific seniority levels within a target employer.
- Analyze an organization's remote versus on-site hiring distribution across geographic regions.
- Identify the primary programming languages, cloud platforms, and tools demanded by a competitor.
- Assess an employer's recent hiring velocity by tracking listings posted over the current week and month.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hirebase/insights-company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_slug": "google"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company_slug` | string | Yes | Hirebase company slug, from companies/search. |
| `job_titles` | array<string> | No | Jobs whose title matches any of these. Keep each to the role itself, 1 to 3 words such as Data Engineer: every word must appear in the job's title, so skills, tools and places go in keywords or the location filters. |
| `keywords` | array<string> | No | Filters to jobs mentioning these words (any of them) in the description, skills, technologies or benefits, such as Python or kubernetes. |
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

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cached": true,
  "company_size_split": [
    {
      "count": 500,
      "key": "Global Enterprise (5001+)",
      "percent": 100
    }
  ],
  "education_split": [
    {
      "count": 459,
      "key": "Bachelor's degree",
      "percent": 91.8
    }
  ],
  "freshness": {
    "avg_days_posted": 6.932,
    "histogram": [
      {
        "count": 43,
        "lower": 4,
        "upper": 5
      }
    ],
    "new_this_month": 1854,
    "new_this_week": 369
  },
  "generated_at": "2026-12-28T06:03:21.003221",
  "headline": {
    "dominant_experience_level": "Senior",
    "median_salary": 199500,
    "new_this_week": 369,
    "pct_disclosing_salary": 63.6,
    "pct_remote": 0.2,
    "salary_currency": "USD",
    "sample_size": 500,
    "top_company": "Google",
    "top_technology": "Google Cloud Platform",
    "total_count": 2523
  },
  "industry_split": [
    {
      "count": 500,
      "key": "Tech, Software & IT Services",
      "percent": 100
    }
  ],
  "job_type_split": [
    {
      "count": 494,
      "key": "Full Time",
      "percent": 98.8
    }
  ],
  "level_breakdown": [
    {
      "count": 4,
      "key": "Entry-Level",
      "percent": 0.8
    }
  ],
  "location_type_split": [
    {
      "count": 497,
      "key": "On-site",
      "percent": 99.4
    }
  ],
  "preview": false,
  "recruiter_agency_rate": 0,
  "salary": {
    "avg": 206198.53046594982,
    "count": 279,
    "currency": "USD",
    "fitted_normal": {
      "mu": 206198.53046594982,
      "sigma": 55834.23150957087
    },
    "histogram": [
      {
        "count": 3,
        "lower": 60000,
        "upper": 80000
      }
    ],
    "max": 367000,
    "min": 73840,
    "p25": 169000,
    "p50": 199500,
    "p75": 235000,
    "p90": 282500
  },
  "salary_by_level": [
    {
      "count": 14,
      "key": "Junior / Associate",
      "p25": 108000,
      "p50": 178500,
      "p75": 178500
    }
  ],
  "salary_by_location_type": [
    {
      "count": 278,
      "key": "On-site",
      "p25": 169000,
      "p50": 199500,
      "p75": 235000
    }
  ],
  "scores": [
    {
      "count": 0,
      "mean": null,
      "name": "novelty_score",
      "stdev": null
    }
  ],
  "scores_by_level": [
    {
      "count": 4,
      "level": "Entry-Level",
      "scores": {
        "benefits_score": 3.775,
        "compensation_value_score": 5.3,
        "coolness_score": 5.3,
        "flexibility_score": 4.85,
        "growth_score": 5.2,
        "impact_autonomy_score": 5.8,
        "prestige_score": 5.35
      }
    }
  ],
  "subindustry_split": [
    {
      "count": 500,
      "key": "Software Development & Engineering",
      "percent": 100
    }
  ],
  "top_benefits": [
    {
      "count": 310,
      "key": "Equity",
      "percent": 62
    }
  ],
  "top_companies": [
    {
      "company_logo": "https://logos.hirebase.org/3f55e9ee-4df5-447a-be4e-cc52b3d9b422/google-320x320-q95.jpg",
      "company_name": "Google",
      "company_slug": "google",
      "count": 500,
      "percent": 100
    }
  ],
  "top_locations": [
    {
      "count": 165,
      "country": "United States",
      "label": "California, United States",
      "percent": 33,
      "region": "California"
    }
  ],
  "top_skills": [
    {
      "count": 141,
      "key": "Cross-functional collaboration",
      "percent": 28.2
    }
  ],
  "top_technologies": [
    {
      "count": 141,
      "key": "Google Cloud Platform",
      "percent": 28.2,
      "slug": "google-cloud-platform"
    }
  ],
  "visa_sponsorship_rate": 0,
  "yoe_median": 6
}
```

### Response fields

| Field | Meaning |
|---|---|
| `headline.total_count` | Total number of job postings matching the query criteria for the specified company. |
| `headline.median_salary` | Median annual compensation across matching postings, denominated in the currency specified by headline.salary_currency. |
| `salary.p50` | 50th percentile (median) annual base salary calculated from postings that disclose compensation. |
| `salary_by_level[].p50` | Median annual salary grouped by seniority tier such as Junior, Mid-Level, or Senior. |
| `freshness.new_this_week` | Number of job postings published within the past seven days. |
| `location_type_split[].percent` | Percentage of postings categorized under a specific work model, such as On-site, Hybrid, or Remote. |
| `top_technologies[].slug` | Standardized identifier for a technology or framework frequently mentioned across the company's job postings. |
| `top_locations[].count` | Total number of job openings located in the specified city, region, or country. |
| `yoe_median` | Median required years of professional experience across matching roles. |

### Notes

- The company_slug must match an identifier resolved through [hirebase/companies-search](companies-search.md).
- Geographic filters require structured objects containing city, region, and country attributes; unstructured location strings are rejected.
- Filter parameters such as job_category, industry, and sub_industry only accept exact predefined system category names, otherwise an error listing valid values is returned.
- Setting days_ago restricts the sample to postings published within that window and excludes all older active listings from the aggregation.
- Data comes from Hirebase and is returned as the source publishes it.

### Pricing

$0.168 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hirebase/insights-company.json`](../../../catalog/models/hirebase/insights-company.json) · Store page: https://www.sandbase.ai/model/hirebase/insights-company
