# MyCareersFuture Singapore Search Jobs API: pricing, parameters and code examples

`mycareersfuture-gov-sg/search-jobs` · data API · MyCareersFuture Singapore · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mycareersfuture-singapore.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mycareersfuture-gov-sg%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding open jobs in Singapore with salary ranges, company UEN, employment types, position levels, districts, and application counts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mycareersfuture-gov-sg%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mycareersfuture-gov-sg%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mycareersfuture-gov-sg/search-jobs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mycareersfuture-gov-sg/search-jobs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mycareersfuture-gov-sg/search-jobs", {});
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
	result, err := c.Run(ctx, "mycareersfuture-gov-sg/search-jobs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mycareersfuture-gov-sg/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page number (default 0).  |
| `limit` | number |  | Maximum jobs to return per page (default 20, max 50).  |
| `query` | string |  | Optional search keyword or employer name (e.g. software engineer, DBS).  |
| `sort_by` | string |  | Sort order: new_posting_date (newest first, default), relevancy (MyCareersFuture's own best-match order), or min_monthly_salary (highest minimum monthly salary first).  |

## Details

This API searches active job postings on MyCareersFuture Singapore and returns matching listings with salary ranges, company identifiers, location details, and application counts. Requests accept an optional keyword or employer name, along with pagination controls and sort preferences such as posting date or minimum salary.

### Use cases

- Tracking hiring demand and salary benchmarks for specific occupations across Singapore districts.
- Monitoring active vacancies and hiring activity for specific employers using company names.
- Aggregating Singapore job opportunities into regional job boards or recruitment feeds.
- Filtering for top-earning roles by sorting search results by minimum monthly salary.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mycareersfuture-gov-sg/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum jobs to return per page (default 20, max 50). |
| `page` | number | No | Zero-based page number (default 0). |
| `query` | string | No | Optional search keyword or employer name (e.g. software engineer, DBS). |
| `sort_by` | string | No | Sort order: new_posting_date (newest first, default), relevancy (MyCareersFuture's own best-match order), or min_monthly_salary (highest minimum monthly salary first). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 20,
  "items": [
    {
      "applications_count": 0,
      "categories": [
        "Sales / Retail"
      ],
      "company_name": "NIPPON SANSO SINGAPORE LTD.",
      "company_uen": "196400172G",
      "district": "D22 Jurong, Jurong Island, Tuas",
      "employment_types": [
        "Permanent"
      ],
      "expiry_date": "2027-01-27",
      "job_post_id": "MCF-2026-2283967",
      "position_levels": [
        "Executive"
      ],
      "posted_date": "2026-12-28",
      "region": "West",
      "salary_max": 5500,
      "salary_min": 3500,
      "salary_type": "Monthly",
      "title": "Industrial Gas Sales Executive",
      "url": "https://www.mycareersfuture.gov.sg/job/0a0194e21232a82c8aaeef34667b26a1",
      "uuid": "0a0194e21232a82c8aaeef34667b26a1"
    }
  ],
  "limit": 20,
  "page": 0,
  "source_url": "https://api.mycareersfuture.gov.sg/v2/jobs?limit=20&page=0&sortBy=new_posting_date",
  "total": 72406
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of job listings matching the query across all pages. |
| `items[].title` | Official title of the job opening. |
| `items[].company_name` | Registered name of the hiring company. |
| `items[].company_uen` | Unique Entity Number (UEN) of the hiring organization in Singapore. |
| `items[].salary_min` | Minimum salary offered, expressed as a number. |
| `items[].salary_max` | Maximum salary offered, expressed as a number. |
| `items[].salary_type` | Pay frequency associated with the salary values, such as Monthly. |
| `items[].district` | Singapore postal district code and associated neighborhood names for the work location. |
| `items[].uuid` | Unique alphanumeric identifier for the listing, matching the ID in the job's public URL. |

### Notes

- Pagination is zero-based via the page parameter, with limit supporting between 1 and 50 items per request (default 20).
- Results can be ordered using sort_by with new_posting_date, relevancy, or min_monthly_salary.
- Use items[].uuid with [mycareersfuture-gov-sg/get-job](get-job.md) to fetch full job descriptions and detailed application requirements.
- Data comes from MyCareersFuture Singapore and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mycareersfuture-gov-sg/search-jobs.json`](../../../catalog/models/mycareersfuture-gov-sg/search-jobs.json) · Store page: https://www.sandbase.ai/model/mycareersfuture-gov-sg/search-jobs
