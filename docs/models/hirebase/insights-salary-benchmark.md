# Hirebase Insights Salary Benchmark API: pricing, parameters and code examples

`hirebase/insights-salary-benchmark` · data API · Hirebase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hirebase.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hirebase%2Finsights-salary-benchmark#inspect)

**Price:** variable (reference: $0.336) · **Modes:** sync

Benchmark a role's posted salary against comparable postings: percentiles, sample size, trend and where a proposed range sits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.336)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Finsights-salary-benchmark#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Finsights-salary-benchmark#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hirebase/insights-salary-benchmark", "job_title": "Software Engineer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hirebase/insights-salary-benchmark', {'job_title': 'Software Engineer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hirebase/insights-salary-benchmark", {
  "job_title": "Software Engineer"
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
	result, err := c.Run(ctx, "hirebase/insights-salary-benchmark", sandbase.Params{
		"job_title": "Software Engineer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hirebase/insights-salary-benchmark` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `days_ago` | number |  | Lookback window in days, 1 to 365. Defaults to 90.  |
| `industry` | array |  | Hirebase industries.  |
| `job_title` | string |  | Role title, when no URL is given.  |
| `yoe_range` | object |  | Years of experience, {"min": 5, "max": 8}.  |
| `job_titles` | array |  | More titles in the same area, to widen the comparison.  |
| `public_url` | string |  | Public job posting URL to benchmark; its role is read from the posting and it wins over the fields below.  |
| `description` | string |  | Job description or notes to refine the comparison.  |
| `salary_range` | object |  | A proposed range to rank against the market, {"min": 160000, "max": 190000, "currency": "USD", "period": "yearly"}.  |
| `sub_industry` | array |  | Hirebase sub-industries; replaces industry when set.  |
| `geo_locations` | array |  | Locations to compare within, as {city, region, country} objects, such as [{"city": "Austin", "region": "Texas", "country": "United States"}]. Plain-text locations are refused.  |
| `location_types` | array |  | Remote, Hybrid and/or In-Person. On-site jobs are In-Person.  |
| `include_expired` | boolean |  | Include jobs that closed inside the window. Defaults to true.  |

## Details

The Hirebase Insights Salary Benchmark API generates a compensation report comparing a target role against active and expired job postings. It accepts either a direct job posting URL or parameters such as job title, experience range, location, and an optional proposed salary range. The response provides percentile distributions, salary histograms, confidence scores, and individual matching job listings.

### Use cases

- Evaluate whether a planned compensation package for a new role is competitive against the current market.
- Benchmark an active job posting URL to analyze how its posted pay compares with competing employer ranges.
- Examine market pay distributions across seniority levels and work modes for compensation band planning.
- Review excluded and included job postings to audit the data sample used to calculate salary percentiles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hirebase/insights-salary-benchmark" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_title": "Software Engineer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `public_url` | string | No | Public job posting URL to benchmark; its role is read from the posting and it wins over the fields below. |
| `job_title` | string | No | Role title, when no URL is given. |
| `job_titles` | array<string> | No | More titles in the same area, to widen the comparison. |
| `yoe_range` | object | No | Years of experience, {"min": 5, "max": 8}. |
| `description` | string | No | Job description or notes to refine the comparison. |
| `salary_range` | object | No | A proposed range to rank against the market, {"min": 160000, "max": 190000, "currency": "USD", "period": "yearly"}. |
| `geo_locations` | array<string> | No | Locations to compare within, as {city, region, country} objects, such as [{"city": "Austin", "region": "Texas", "country": "United States"}]. Plain-text locations are refused. |
| `location_types` | array<string> | No | Remote, Hybrid and/or In-Person. On-site jobs are In-Person. |
| `industry` | array<string> | No | Hirebase industries. |
| `sub_industry` | array<string> | No | Hirebase sub-industries; replaces industry when set. |
| `days_ago` | number | No | Lookback window in days, 1 to 365. Defaults to 90. |
| `include_expired` | boolean | No | Include jobs that closed inside the window. Defaults to true. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "audited_salary": {
    "count": 691,
    "fitted_normal": {
      "mu": 158910.09,
      "sigma": 50816.24
    },
    "histogram": [
      {
        "count": 1,
        "lower": 0,
        "upper": 50000
      }
    ],
    "max": 515000,
    "min": 48880,
    "p25": 123625,
    "p5": 88048.8,
    "p50": 152000,
    "p75": 195150,
    "p90": 242100,
    "p95": 269635
  },
  "confidence": {
    "grade": "high",
    "label": "High — defensible for a posted-range decision",
    "reasons": [],
    "salary_n": 691,
    "sample_size": 800,
    "widen_axes": []
  },
  "excluded": [
    {
      "city": null,
      "company_logo": null,
      "company_name": "True Talent Solutions Partners",
      "company_size_bucket": null,
      "company_slug": "true-talent-solutions-partners-5c1a0b",
      "country": "United States",
      "currency": "USD",
      "cut": "area",
      "date_expired": null,
      "date_posted": "2026-12-28",
      "exclude_reasons": [
        "non_us_location"
      ],
      "experience_level": "Senior",
      "experience_level_source": "api",
      "expired": false,
      "id": "6b31c92cff51b352b0f139a6",
      "job_title": "Software Engineer, AI Agents",
      "location": "Remote; Canada (Remote); United States (Remote)",
      "location_type": "Remote",
      "locations": [
        {
          "city": null,
          "country": "United States",
          "region": null
        }
      ],
      "region": null,
      "salary_annual_max": null,
      "salary_annual_min": null,
      "salary_basis": "year",
      "salary_max": 320000,
      "salary_mid": null,
      "salary_min": 200000,
      "salary_period": "yearly",
      "yoe_max": 12,
      "yoe_min": 5
    }
  ],
  "excluded_total": 109,
  "expanded": null,
  "fallbacks": {
    "applied": [],
    "probes": {},
    "requested_geo": [
      {
        "country": "United States"
      }
    ],
    "requested_yoe": null
  },
  "generated_at": "2026-12-28T07:13:54.809577+00:00",
  "listings": [
    {
      "city": null,
      "company_logo": null,
      "company_name": "EngineeRD Solutions",
      "company_size_bucket": null,
      "company_slug": "engineerd-solutions",
      "country": "United States",
      "currency": "USD",
      "cut": "area",
      "date_expired": null,
      "date_posted": "2026-12-26",
      "exclude_reasons": [],
      "experience_level": "Junior / Associate",
      "experience_level_source": "api",
      "expired": false,
      "id": "6b2f177be850b27257d7e0da",
      "job_title": "Internship - Compliance Software Engineer",
      "location": "Remote",
      "location_type": "Remote",
      "locations": [
        {
          "city": null,
          "country": "United States",
          "region": null
        }
      ],
      "region": null,
      "salary_annual_max": 52000,
      "salary_annual_min": 45760,
      "salary_basis": "hour",
      "salary_max": 25,
      "salary_mid": 48880,
      "salary_min": 22,
      "salary_period": "hourly",
      "yoe_max": null,
      "yoe_min": 1
    }
  ],
  "listings_total": 691,
  "market": {
    "company_count": 322,
    "company_size_split": [],
    "cuts": [
      {
        "cut": "area",
        "fetched": 400,
        "label": "United States, all work modes",
        "pages": 4,
        "searchmeta_count": 35311,
        "source": "live",
        "unique": 400
      }
    ],
    "dominant_experience_level": "Entry-Level",
    "expired_count": 360,
    "industry_split": [],
    "live_count": 331,
    "new_this_week": null,
    "pay_basis_split": [
      {
        "count": 668,
        "key": "year"
      }
    ],
    "pct_disclosing_salary": 86.4,
    "pct_remote": 15.5,
    "posted_range": {
      "max": {
        "count": 679,
        "p25": 145600,
        "p50": 184700,
        "p75": 227400
      },
      "min": {
        "count": 679,
        "p25": 95900,
        "p50": 124000,
        "p75": 160000
      }
    },
    "salary": {
      "count": 691,
      "currency": "USD",
      "fitted_normal": {
        "mu": 158910.09,
        "sigma": 50816.24
      },
      "histogram": [
        {
          "count": 1,
          "lower": 0,
          "upper": 50000
        }
      ],
      "max": 515000,
      "min": 48880,
      "p25": 123625,
      "p5": 88048.8,
      "p50": 152000,
      "p75": 195150,
      "p90": 242100,
      "p95": 269635
    },
    "salary_by_level": [
      {
        "count": 21,
        "key": "Entry-Level",
        "max": 200000,
        "min": 52000,
        "p25": 72500,
        "p5": 55000,
        "p50": 93800,
        "p75": 129000,
        "p90": 147500,
        "p95": 151050
      }
    ],
    "salary_by_location_type": [
      {
        "count": 464,
        "key": "In-Person",
        "max": 370500,
        "min": 52000,
        "p25": 123962.5,
        "p5": 87664.64,
        "p50": 155000,
        "p75": 197750,
        "p90": 240510,
        "p95": 262417.5
      }
    ],
    "salary_by_month": [
      {
        "count": 2,
        "key": "2024-05",
        "max": 145000,
        "min": 125000,
        "p25": 130000,
        "p5": 126000,
        "p50": 135000,
        "p75": 140000,
        "p90": 143000,
        "p95": 144000
      }
    ],
    "salary_by_source": [
      {
        "count": 331,
        "key": "live",
        "max": 515000,
        "min": 48880,
        "p25": 123925,
        "p5": 88700,
        "p50": 156450,
        "p75": 200000,
        "p90": 260000,
        "p95": 287850
      }
    ],
    "sample_size": 691,
    "top_companies": [
      {
        "count": 32,
        "key": "Amazon"
      }
    ],
    "top_company": "Amazon",
    "top_locations": [
      {
        "count": 59,
        "key": "Remote"
      }
    ],
    "top_technologies": [],
    "top_technology": null,
    "total_count": 800,
    "widened": false
  },
  "markets": [
    {
      "count": 691,
      "fitted_normal": {
        "mu": 158910.09,
        "sigma": 50816.24
      },
      "histogram": [
        {
          "count": 1,
          "lower": 0,
          "upper": 50000
        }
      ],
      "key": "all",
      "label": "All",
      "max": 515000,
      "min": 48880,
      "p25": 123625,
      "p5": 88048.8,
      "p50": 152000,
      "p75": 195150,
      "p90": 242100,
      "p95": 269635,
      "type": "all"
    }
  ],
  "methodology": {
    "currency": "the benchmark country's currency (US → USD, UK → GBP, …); otherwise the currency most matching postings use",
    "insights_sample": "none — size, level, location, and peer slices are computed from the audited listings pulled in Step 1",
    "listings": "jolby_dsde.get_jobs_v2 with the same kwargs as /v2/jobs/search (no Hirebase HTTP client). Each labeled cut runs on live `jobs` and, unless include_expired=fa...",
    "primary_cut": "requested filters are always recorded; if the requested YOE or location is too thin, charts use a labeled fallback (YOE lowered 2–4 years, or city→state→coun...",
    "query_expansion": "DeepSeek Flash expands 24–48 same-area titles that would sit in the same posted-salary band, plus a YOE band (years, not experience_levels). Two searches: ci...",
    "similar_companies": "joby_db.companies via company_index (same Atlas index as the API). Talent-market industries (Tech when the seed is dual-industry), exact employee-count bucke...",
    "unit": "posted annual midpoints in the market currency (not accepted offers or equity); hourly, daily, weekly, and monthly pay is annualized at 2,080 h / 260 d / 52 ..."
  },
  "mos_slices": [],
  "params": {
    "applied_geo": [
      {
        "country": "United States"
      }
    ],
    "applied_yoe": {
      "max": null,
      "min": null
    },
    "days_ago": 90,
    "description": null,
    "include_expired": true,
    "industry": null,
    "job_titles": [
      "Software Engineer"
    ],
    "location_types": null,
    "public_url": null,
    "requested_geo": [
      {
        "country": "United States"
      }
    ],
    "requested_yoe": null,
    "salary_range": null,
    "sub_industry": null,
    "title": "Software Engineer"
  },
  "peer_insights": null,
  "peers": [],
  "proposed": null,
  "proposed_vs_peers": null,
  "query_expansion": {
    "adjacent_experience": [],
    "axes": [
      {
        "field": "job_titles",
        "from_value": [
          "Software Engineer"
        ],
        "reason": "same-family title aliases",
        "to_value": [
          "Software Engineer"
        ]
      }
    ],
    "experience_levels": [],
    "family": null,
    "geo": {
      "city": null,
      "coordinates": null,
      "country": "United States",
      "radius_miles": 35,
      "region": null
    },
    "job_titles": [
      "Software Engineer"
    ],
    "keywords": [
      "software development"
    ],
    "local_query": {
      "currency": "USD",
      "cut": "area",
      "days_ago": 90,
      "geo_locations": [
        {
          "country": "United States"
        }
      ],
      "geofilter_params": null,
      "industry": null,
      "job_titles": [
        "Software Engineer"
      ],
      "keywords": [],
      "label": "United States, all work modes",
      "location_types": [],
      "yoe": null
    },
    "model": "deepseek/deepseek-v4-flash-0731",
    "posting_excerpt": null,
    "queries": [
      {
        "currency": "USD",
        "cut": "area",
        "days_ago": 90,
        "geo_locations": [
          {
            "country": "United States"
          }
        ],
        "geofilter_params": null,
        "industry": null,
        "job_titles": [
          "Software Engineer"
        ],
        "keywords": [],
        "label": "United States, all work modes",
        "location_types": [],
        "yoe": null
      }
    ],
    "rationale": [
      "Software engineering is a broad labor market; included backend, frontend, full stack, and platform roles."
    ],
    "remote": {
      "eligibility": "state_locked",
      "exclude_international": true,
      "include": false,
      "locked_regions": [],
      "notes": "No state in seed; remote not included",
      "office_radius_miles": 35
    },
    "remote_query": null,
    "seed_titles": [
      "Software Engineer"
    ],
    "source": "llm",
    "yoe": {
      "max": null,
      "min": null
    }
  },
  "salary_by_location": [
    {
      "count": 59,
      "fitted_normal": {
        "mu": 140900.29,
        "sigma": 34651.36
      },
      "histogram": [
        {
          "count": 1,
          "lower": 0,
          "upper": 50000
        }
      ],
      "key": "Remote",
      "max": 473000,
      "min": 48880,
      "p25": 122800,
      "p5": 95531.6,
      "p50": 139950,
      "p75": 173750,
      "p90": 195000,
      "p95": 220500
    }
  ],
  "sample_plan": {
    "applied_geo": [
      {
        "country": "United States"
      }
    ],
    "applied_yoe": {
      "max": null,
      "min": null
    },
    "cuts": [
      {
        "cut": "area",
        "fetched": 400,
        "label": "United States, all work modes",
        "pages": 4,
        "searchmeta_count": 35311,
        "source": "live",
        "unique": 400
      }
    ],
    "fetched": 800,
    "pages": 8,
    "rule": "N cuts × live jobs + jobs_expired (date_expired last 90d), stop on short page, cap 400/cut",
    "salary_matches": 691,
    "target": 400,
    "total_matches": 800
  },
  "seeds": [],
  "size_slices": [
    {
      "count": 54,
      "label": "Seed (1-50)",
      "p25": 145625,
      "p50": 174275,
      "p75": 223125
    }
  ],
  "version": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `audited_salary.p50` | Median annual salary across the filtered benchmark sample, expressed in the local currency. |
| `audited_salary.histogram[]` | Distribution buckets indicating listing counts between lower and upper salary thresholds. |
| `confidence.grade` | Qualitative assessment of data reliability based on available salary sample size, such as 'high'. |
| `listings[].salary_annual_min` | Normalized minimum annual salary for an included job posting. |
| `listings[].salary_annual_max` | Normalized maximum annual salary for an included job posting. |
| `listings[].experience_level` | Classified seniority category of the posting, such as 'Junior / Associate' or 'Senior'. |
| `excluded[].exclude_reasons[]` | List of triggers explaining why a matched listing was omitted from the benchmark calculation, such as 'duplicate' or 'non_us_location'. |
| `market.pct_disclosing_salary` | Percentage of postings in the analyzed market slice that published compensation details. |
| `market.salary_by_level[]` | Salary percentile statistics and counts broken down by specific experience levels. |

### Notes

- Providing `public_url` overrides all other query filters such as `job_title`, `description`, and `yoe_range`.
- `geo_locations` requires structured objects containing `city`, `region`, and `country` keys; unstructured plain-text locations are rejected.
- Benchmark generation can take up to one minute to complete.
- For broader role discovery or inspecting specific company listings, use [hirebase/jobs-search](jobs-search.md) or [hirebase/companies-jobs](companies-jobs.md).
- Data comes from Hirebase and is returned as the source publishes it.

### Pricing

$0.336 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hirebase/insights-salary-benchmark.json`](../../../catalog/models/hirebase/insights-salary-benchmark.json) · Store page: https://www.sandbase.ai/model/hirebase/insights-salary-benchmark
