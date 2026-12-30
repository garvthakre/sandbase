# Hirebase Insights Market API: pricing, parameters and code examples

`hirebase/insights-market` · data API · Hirebase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hirebase.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hirebase%2Finsights-market#inspect)

**Price:** variable (reference: $0.168) · **Modes:** sync

Aggregate a job market in one call: which companies hire most, salary percentiles, remote share and top technologies for jobs matching the filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.168)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Finsights-market#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Finsights-market#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hirebase/insights-market"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hirebase/insights-market', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hirebase/insights-market", {});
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
	result, err := c.Run(ctx, "hirebase/insights-market", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hirebase/insights-market` with the body above minus `model`.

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
| `top_companies_limit` | number |  | How many top hiring companies to return, 1 to 50. Defaults to 10.  |
| `hide_recruiting_agencies` | boolean |  | true leaves out jobs posted by recruiting agencies.  |

## Details

This API returns aggregated labor market metrics for job listings that match specified search criteria, including salary percentiles, remote work distribution, experience levels, and top hiring companies. It accepts optional filters for job titles, keywords, company domains, location types, geographic coordinates, industries, and salary ranges. Sending an empty request body generates an aggregate summary across all active job postings.

### Use cases

- Benchmark compensation bands and salary percentiles across different seniority levels for a specific role.
- Evaluate the market share of remote, hybrid, and on-site job openings within a geographic region.
- Identify the most active hiring employers and in-demand skills within a target industry.
- Assess the availability and requirements for entry-level roles across different company sizes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hirebase/insights-market" \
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
| `top_companies_limit` | number | No | How many top hiring companies to return, 1 to 50. Defaults to 10. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cached": false,
  "company_size_split": [
    {
      "count": 123,
      "key": "Global Enterprise (5001+)",
      "percent": 24.6
    }
  ],
  "education_split": [
    {
      "count": 120,
      "key": "Bachelor's degree",
      "percent": 24
    }
  ],
  "freshness": {
    "avg_days_posted": 0,
    "histogram": [
      {
        "count": 500,
        "lower": 0,
        "upper": 0
      }
    ],
    "new_this_month": 3605620,
    "new_this_week": 822787
  },
  "generated_at": "2026-12-28T05:43:32.435281",
  "headline": {
    "dominant_experience_level": "Entry-Level",
    "median_salary": 46800,
    "new_this_week": 822787,
    "pct_disclosing_salary": 31.2,
    "pct_remote": 11.8,
    "salary_currency": "USD",
    "sample_size": 500,
    "top_company": "株式会社綜合キャリアオプション",
    "top_technology": null,
    "total_count": 9615875
  },
  "industry_split": [
    {
      "count": 207,
      "key": "Corporate Services",
      "percent": 41.4
    }
  ],
  "job_type_split": [
    {
      "count": 329,
      "key": "Full Time",
      "percent": 65.8
    }
  ],
  "level_breakdown": [
    {
      "count": 156,
      "key": "Entry-Level",
      "percent": 31.2
    }
  ],
  "location_type_split": [
    {
      "count": 431,
      "key": "On-site",
      "percent": 86.2
    }
  ],
  "preview": false,
  "recruiter_agency_rate": 41.4,
  "salary": {
    "avg": 85149.29285714286,
    "count": 112,
    "currency": "USD",
    "fitted_normal": {
      "mu": 85149.29285714286,
      "sigma": 71641.47963500308
    },
    "histogram": [
      {
        "count": 61,
        "lower": 0,
        "upper": 50000
      }
    ],
    "max": 360000,
    "min": 28600,
    "p25": 37923.6,
    "p50": 46800,
    "p75": 115000,
    "p90": 177500
  },
  "salary_by_level": [
    {
      "count": 41,
      "key": "Entry-Level",
      "p25": 41600,
      "p50": 46800,
      "p75": 115000
    }
  ],
  "salary_by_location_type": [
    {
      "count": 88,
      "key": "On-site",
      "p25": 35152,
      "p50": 41194.399999999994,
      "p75": 58502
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
      "count": 156,
      "level": "Entry-Level",
      "scores": {
        "benefits_score": 4.386,
        "compensation_value_score": 5.038,
        "coolness_score": 4.865,
        "flexibility_score": 4.3,
        "growth_score": 4.847,
        "impact_autonomy_score": 5.204,
        "prestige_score": 5.051
      }
    }
  ],
  "subindustry_split": [
    {
      "count": 176,
      "key": "Staffing & Recruiting",
      "percent": 35.2
    }
  ],
  "top_benefits": [
    {
      "count": 36,
      "key": "401(k) Retirement Savings Plan",
      "percent": 7.2
    }
  ],
  "top_companies": [
    {
      "company_logo": "https://logos.hirebase.org/54e4e45a-f946-4969-a92e-92862ddf9ab0/logo-320x320-q95.jpg",
      "company_name": "株式会社綜合キャリアオプション",
      "company_slug": "株式会社綜合キャリアオプション",
      "count": 50,
      "percent": 10
    }
  ],
  "top_locations": [
    {
      "count": 54,
      "country": "Japan",
      "label": "Japan",
      "percent": 10.8,
      "region": null
    }
  ],
  "top_skills": [
    {
      "count": 117,
      "key": "Communication",
      "percent": 23.4
    }
  ],
  "top_technologies": [],
  "visa_sponsorship_rate": 0.4,
  "yoe_median": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `headline.total_count` | Total count of job postings matching the request filters. |
| `headline.pct_remote` | Percentage of matching job postings that are fully remote. |
| `salary.currency` | Three-letter ISO currency code used for all salary values in the response. |
| `salary.p50` | Median annual salary across all matching postings that disclose compensation. |
| `salary.histogram[].count` | Number of salary observations falling between the annual amounts defined by lower and upper. |
| `salary_by_level[].p50` | Median annual salary for the experience level specified by key. |
| `location_type_split[].percent` | Percentage of postings classified under the work arrangement named in key (such as On-site, Remote, or Hybrid). |
| `top_companies[].count` | Total number of job listings posted by the employer. |
| `top_skills[].percent` | Percentage of matching job postings that mention the skill. |

### Notes

- The geo_locations filter requires structured objects containing city, region, or country keys; unstructured location strings are not supported.
- The industry, sub_industry, and job_category parameters strictly accept platform taxonomy values and will return an error along with the allowed list if an invalid name is supplied.
- For company filtering, company_domain is preferred over company_name to ensure matching across alternate spellings and subsidiaries.
- To view individual job postings rather than aggregate market statistics, use [hirebase/jobs-search](jobs-search.md).
- Data comes from Hirebase and is returned as the source publishes it.

### Pricing

$0.168 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hirebase/insights-market.json`](../../../catalog/models/hirebase/insights-market.json) · Store page: https://www.sandbase.ai/model/hirebase/insights-market
