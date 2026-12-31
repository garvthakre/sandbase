# ATS Job Boards Multi-Company Search API: pricing, parameters and code examples

`ats-jobs/search` · data API · ATS Job Boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ats-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ats-jobs%2Fsearch#inspect)

**Price:** $0.016791 per run in this example (actual price may vary) · **Modes:** sync

Search open job listings across multiple company career sites by keyword, category, or specific employer boards. Returns matching roles sorted newest first with location, department, and salary details where available.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.016791 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.016791)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ats-jobs%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ats-jobs%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ats-jobs/search", "keyword": "engineer"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ats-jobs/search', {'keyword': 'engineer'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ats-jobs/search", {
  "keyword": "engineer"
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
	result, err := c.Run(ctx, "ats-jobs/search", sandbase.Params{
		"keyword": "engineer",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ats-jobs/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string | yes | Words to match, up to 100 characters, taken literally: intern also finds International. Jobs are matched on title, department and location; employers matches the employer name.  |
| `category` | string |  | Industry: ai, fintech, cloud_infra, saas_dev, consumer_social or biotech_autonomy. Reads well-known employers of that industry; the default is ai, or all of them in employers. salary_benchmarks takes only ai, fintech,…  |
| `location` | string |  | Words of the location as the employer writes it, such as London or San Francisco.  |
| `companies` | string |  | Employers to read, as an array or a comma-separated string of up to 6, or 8 in compare_companies, such as greenhouse:stripe,ashby:linear; board links work too. A name without a system is read as Greenhouse. Leave out…  |
| `department` | string |  | Words of the department, such as Engineering; part of the name works. Greenhouse lists carry no department, so it works only for Ashby, Lever and Workable boards.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token.  |
| `workplace_type` | string |  | Way of working: remote, hybrid or onsite. Leave it out for all. Greenhouse and Workable jobs can only be told apart as remote. onsite also returns jobs that do not state one.  |

## Details

This endpoint returns open positions across multiple applicant tracking systems, including Ashby, Greenhouse, Lever, and Workable. Queries accept a keyword, an industry category, or an explicit list of up to six employer identifiers. Results include position titles, direct application links, remote policies, and compensation details when provided by the employer.

### Use cases

- Aggregate open engineering listings across targeted competitors in a specific industry category.
- Monitor new job openings across selected employers on Ashby and Lever.
- Filter multi-company employment opportunities by location and remote work policy.
- Track compensation ranges and salary disclosures across hiring companies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ats-jobs/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "engineer"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Words to match, up to 100 characters, taken literally: intern also finds International. Jobs are matched on title, department and location; employers matches the employer name. |
| `category` | string | No | Industry: ai, fintech, cloud_infra, saas_dev, consumer_social or biotech_autonomy. Reads well-known employers of that industry; the default is ai, or all of them in employers. salary_benchmarks takes only ai, fintech, saas_dev and biotech_autonomy. |
| `companies` | string | No | Employers to read, as an array or a comma-separated string of up to 6, or 8 in compare_companies, such as greenhouse:stripe,ashby:linear; board links work too. A name without a system is read as Greenhouse. Leave out category when you use it. |
| `department` | string | No | Words of the department, such as Engineering; part of the name works. Greenhouse lists carry no department, so it works only for Ashby, Lever and Workable boards. |
| `location` | string | No | Words of the location as the employer writes it, such as London or San Francisco. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token. |
| `workplace_type` | string | No | Way of working: remote, hybrid or onsite. Leave it out for all. Greenhouse and Workable jobs can only be told apart as remote. onsite also returns jobs that do not state one. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "search",
  "count": 20,
  "next_page_token": "pt1.s5cj3nEtvBU_VzidwDVOJSScCB6mBHoOxlQub9OMXUpM5mkriFzGsiXPyoQH2cdcPH8SKHfnUMS5yykBHN56Lh15H7MLDG4EbEsmqa5XiGlDzobUT0L6C3PwSbkfXHRanTzWVqP3t9zEO_LUS-L_c_Sbi...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "ats_jobs",
  "results": [
    {
      "apply_url": "https://jobs.ashbyhq.com/cohere/6986213a-a2c4-4fc4-9679-6c444d37dce3/application",
      "ats": "ashby",
      "collected_at": "2026-12-27T18:12:24+00:00",
      "company": "cohere",
      "company_name": "Cohere",
      "department": "Engineering & Infra",
      "employment_type": "FullTime",
      "is_remote": true,
      "job_id": "6986213a-a2c4-4fc4-9679-6c444d37dce3",
      "location": "Berlin",
      "platform": "ats_jobs",
      "published_at": "2026-12-24T19:54:24.299000+00:00",
      "rank": 1,
      "team": "Infrastructure",
      "title": "Senior Software Engineer, North Foundation",
      "total_count": 569,
      "updated_at": "2026-12-24T19:54:24.299000+00:00",
      "url": "https://jobs.ashbyhq.com/cohere/6986213a-a2c4-4fc4-9679-6c444d37dce3",
      "workplace_type": "hybrid"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].title` | The official title of the open position. |
| `results[].company_name` | The name of the hiring employer. |
| `results[].ats` | The applicant tracking system hosting the job posting, such as Ashby, Greenhouse, Lever, or Workable. |
| `results[].location` | The geographic location or office locations associated with the role. |
| `results[].apply_url` | The direct web address to the employer application page. |
| `results[].workplace_type` | The work arrangement designation, such as remote, hybrid, or onsite. |
| `results[].compensation_summary` | A text summary of salary ranges, bonuses, and equity options when reported by the employer. |
| `next_page_token` | The pagination token required to retrieve the subsequent page of results. |

### Notes

- Supply up to six employers formatted as ats:name or omit the parameter to search default companies within a chosen industry category.
- Pagination advances 20 results per request by passing next_page_token into the page_token parameter of the following query.
- Greenhouse and Workable listings do not include salary information and only identify workplace flexibility when labeled remote.

### Pricing

$0.016791 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ats-jobs/search.json`](../../../catalog/models/ats-jobs/search.json) · Store page: https://www.sandbase.ai/model/ats-jobs/search
