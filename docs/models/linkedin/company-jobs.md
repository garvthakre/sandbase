# LinkedIn Company Jobs API: pricing, parameters and code examples

`linkedin/company-jobs` · data API · LinkedIn · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/linkedin.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=linkedin%2Fcompany-jobs#inspect)

**Price:** $0.028571 per call · **Modes:** sync

Retrieve active job postings for specified LinkedIn companies using vanity names or numeric company IDs. Filter listings by keyword, location, seniority level, and posting date.

## Pricing

- **$0.028571 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=linkedin%2Fcompany-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=linkedin%2Fcompany-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "linkedin/company-jobs", "company": "google"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('linkedin/company-jobs', {'company': 'google'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("linkedin/company-jobs", {
  "company": "google"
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
	result, err := c.Run(ctx, "linkedin/company-jobs", sandbase.Params{
		"company": "google",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/linkedin/company-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | integer |  | First page to fetch, from 1 to 100. Each page contains up to 10 jobs. default `1` |
| `geoId` | string |  | Numeric LinkedIn geographic location ID. Required when radius is supplied.  |
| `fields` | string |  | Comma-separated job fields to include. job_id and job_title are always included.  |
| `radius` | integer |  | Search radius in kilometres, at least 1. Requires geoId.  |
| `sortBy` | string |  | Sort order. Date sorting applies to the jobs returned in this response. Available Values: - `relevance`: Keep relevance ordering - `date`: Sort the returned jobs from newest to oldest one of: `relevance`, `date`; default `"relevance"` |
| `company` | string |  | Comma-separated LinkedIn company vanity names or company page URLs, up to 10. Supply companyId or company. An unknown vanity name fails the request.  |
| `keyword` | string |  | Optional job keyword to search within the selected companies.  |
| `location` | string |  | Free-text location, such as London, United Kingdom.  |
| `numPages` | integer |  | Number of consecutive pages to fetch, from 1 to 20. The last requested page must not exceed 100. default `1` |
| `companyId` | string |  | Comma-separated numeric LinkedIn company IDs, up to 10. Supply companyId or company. Companies are matched as a union; a page may contain jobs from only some selected companies.  |
| `datePosted` | string |  | Job posting age filter. Available Values: - `all`: All posting dates - `today`: Posted within the last 24 hours - `3days`: Posted within the last 72 hours - `week`: Posted within the last 7 days - `month`: Posted… one of: `all`, `today`, `3days`, `week`, `month`; default `"all"` |
| `includeDetails` | boolean |  | Fetch details for up to 100 jobs per request in addition to search cards. Employment and seniority filters enable details regardless of this value. default `true` |
| `remoteJobsOnly` | boolean |  | Return only jobs with an explicit remote marker. This best-effort filter may omit remote jobs. default `false` |
| `employmentTypes` | array |  | Comma-separated employment types. Applying this filter enables job details and may return fewer jobs than the requested page size. Available Values: - `FULLTIME`: Full-time employment - `PARTTIME`: Part-time employment…  |
| `seniorityLevels` | array |  | Comma-separated seniority levels. Applying this filter enables job details and may return fewer jobs than the requested page size. Available Values: - `Internship`: Internship positions - `Entry level`: Entry-level…  |

## Details

This endpoint returns job postings from up to 10 specified employers, including role descriptions, locations, seniority levels, and application links. Requests require either a company vanity name or a numeric company ID. Additional parameters allow filtering by keyword, location radius, posting age, and employment type.

### Use cases

- Track competitor hiring volume across specific departments and job titles.
- Aggregate open roles from target employers into an internal recruitment feed.
- Monitor hiring spikes at selected companies to identify business growth.
- Filter recent job openings by seniority level and location for talent acquisition.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/linkedin/company-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "google"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `companyId` | string | No | Comma-separated numeric LinkedIn company IDs, up to 10. Supply companyId or company. Companies are matched as a union; a page may contain jobs from only some selected companies. |
| `company` | string | No | Comma-separated LinkedIn company vanity names or company page URLs, up to 10. Supply companyId or company. An unknown vanity name fails the request. |
| `keyword` | string | No | Optional job keyword to search within the selected companies. |
| `location` | string | No | Free-text location, such as London, United Kingdom. |
| `page` | integer | No | First page to fetch, from 1 to 100. Each page contains up to 10 jobs. |
| `numPages` | integer | No | Number of consecutive pages to fetch, from 1 to 20. The last requested page must not exceed 100. |
| `geoId` | string | No | Numeric LinkedIn geographic location ID. Required when radius is supplied. |
| `sortBy` | string | No | Sort order. Date sorting applies to the jobs returned in this response.

Available Values:
- `relevance`: Keep relevance ordering
- `date`: Sort the returned jobs from newest to oldest |
| `datePosted` | string | No | Job posting age filter.

Available Values:
- `all`: All posting dates
- `today`: Posted within the last 24 hours
- `3days`: Posted within the last 72 hours
- `week`: Posted within the last 7 days
- `month`: Posted within the last 30 days |
| `employmentTypes` | array<string> | No | Comma-separated employment types. Applying this filter enables job details and may return fewer jobs than the requested page size.

Available Values:
- `FULLTIME`: Full-time employment
- `PARTTIME`: Part-time employment
- `CONTRACTOR`: Contract employment
- `INTERN`: Internship employment |
| `seniorityLevels` | array<string> | No | Comma-separated seniority levels. Applying this filter enables job details and may return fewer jobs than the requested page size.

Available Values:
- `Internship`: Internship positions
- `Entry level`: Entry-level positions
- `Associate`: Associate positions
- `Mid-Senior level`: Mid-senior-level positions
- `Director`: Director positions
- `Executive`: Executive positions
- `Not Applicable`: Positions without an applicable seniority level |
| `remoteJobsOnly` | boolean | No | Return only jobs with an explicit remote marker. This best-effort filter may omit remote jobs. |
| `includeDetails` | boolean | No | Fetch details for up to 100 jobs per request in addition to search cards. Employment and seniority filters enable details regardless of this value. |
| `radius` | integer | No | Search radius in kilometres, at least 1. Requires geoId. |
| `fields` | string | No | Comma-separated job fields to include. job_id and job_title are always included. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
[
  {
    "apply_options": [
      {
        "apply_link": "https://www.linkedin.com/jobs/view/senior-cpu-rtl-engineer-silicon-at-google-4497514480",
        "is_direct": false,
        "publisher": "LinkedIn"
      }
    ],
    "employer_linkedin_url": "https://www.linkedin.com/company/google",
    "employer_logo": "https://media.licdn.com/dms/image/v2/D4E0BAQGv3cqOuUMY7g/company-logo_100_100/B4EZmhegXHGcAU-/0/1759350753990/google_logo?e=2147483647&v=beta&t=zYekdwB_mnXar...",
    "employer_name": "Google",
    "employer_reviews": null,
    "employer_website": null,
    "job_applicants_count": null,
    "job_applicants_label": null,
    "job_apply_is_direct": false,
    "job_apply_link": "https://www.linkedin.com/jobs/view/senior-cpu-rtl-engineer-silicon-at-google-4497514480",
    "job_benefits": null,
    "job_benefits_strings": null,
    "job_city": "Portland",
    "job_country": "US",
    "job_description": "In most instances, this position requires in-person interviews as part of the hiring process.\nNote: By applying to this position you will have an opportunity...",
    "job_employment_type": "Full-time",
    "job_employment_types": [
      "FULLTIME"
    ],
    "job_function": null,
    "job_google_link": null,
    "job_highlights": {},
    "job_id": "bGlua2VkaW46NDQ5NzUxNDQ4MA",
    "job_industries": [
      "Information Services and Technology"
    ],
    "job_is_remote": null,
    "job_latitude": null,
    "job_linkedin_badges": [
      "Be an early applicant"
    ],
    "job_linkedin_company_id": "1441",
    "job_location": "Portland, OR",
    "job_longitude": null,
    "job_max_salary": null,
    "job_min_salary": null,
    "job_onet_job_zone": null,
    "job_onet_soc": null,
    "job_position": 0,
    "job_posted_at": "4 days ago",
    "job_posted_at_date": "2026-12-25",
    "job_posted_at_datetime_utc": "2026-12-25T00:00:00.000Z",
    "job_posted_at_linkedin_label": "3 days ago",
    "job_posted_at_timestamp": 1798156800,
    "job_publisher": "LinkedIn",
    "job_salary": null
  }
]
```

### Response fields

| Field | Meaning |
|---|---|
| `[].job_id` | Unique string identifier assigned to the job listing. |
| `[].job_title` | Official title of the open position. |
| `[].employer_name` | Name of the hiring company. |
| `[].employer_linkedin_url` | URL to the employer's LinkedIn company page. |
| `[].job_location` | City, state, or region text for the position. |
| `[].job_description` | Text summary or full description of the job responsibilities and qualifications. |
| `[].job_posted_at_date` | Date the job was posted in YYYY-MM-DD format. |
| `[].job_seniority_level` | Target experience level for the role, such as Mid-Senior level or Entry level. |
| `[].apply_options[].apply_link` | Web address to access the application for the job. |

### Notes

- Supply either company or companyId with up to 10 comma-separated entries per request.
- Each page contains up to 10 jobs, configurable via page (up to 100) and numPages (up to 20).
- Filtering with radius requires a numeric geoId parameter.
- Setting employmentTypes or seniorityLevels enables job details retrieval and may yield fewer jobs than the default page limit.

### Pricing

$0.028571 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/linkedin/company-jobs.json`](../../../catalog/models/linkedin/company-jobs.json) · Store page: https://www.sandbase.ai/model/linkedin/company-jobs
