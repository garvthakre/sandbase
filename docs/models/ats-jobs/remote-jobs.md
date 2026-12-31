# ATS Job Boards Remote and Hybrid Openings API: pricing, parameters and code examples

`ats-jobs/remote-jobs` · data API · ATS Job Boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ats-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ats-jobs%2Fremote-jobs#inspect)

**Price:** $0.016791 per run in this example (actual price may vary) · **Modes:** sync

List remote and hybrid job openings across employer career boards by industry category or specific company names.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.016791 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.016791)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ats-jobs%2Fremote-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ats-jobs%2Fremote-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ats-jobs/remote-jobs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ats-jobs/remote-jobs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ats-jobs/remote-jobs", {});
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
	result, err := c.Run(ctx, "ats-jobs/remote-jobs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ats-jobs/remote-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `keyword` | string |  | Words to match, up to 100 characters, taken literally: intern also finds International. Jobs are matched on title, department and location; employers matches the employer name.  |
| `category` | string |  | Industry: ai, fintech, cloud_infra, saas_dev, consumer_social or biotech_autonomy. Reads well-known employers of that industry; the default is ai, or all of them in employers. salary_benchmarks takes only ai, fintech,…  |
| `companies` | string |  | Employers to read, as an array or a comma-separated string of up to 6, or 8 in compare_companies, such as greenhouse:stripe,ashby:linear; board links work too. A name without a system is read as Greenhouse. Leave out…  |
| `department` | string |  | Words of the department, such as Engineering; part of the name works. Greenhouse lists carry no department, so it works only for Ashby, Lever and Workable boards.  |
| `page_token` | string |  | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token.  |

## Details

This endpoint returns open remote positions listed on public career boards across Greenhouse, Lever, Ashby, and Workable. It accepts a specific list of employers or checks standard company lists by industry category. Results return up to 20 positions per page ordered by newest listings first.

### Use cases

- Aggregate open remote engineering roles across targeted tech employers into an internal job board.
- Track hiring activity and compensation bands across competitors in specific sectors like artificial intelligence.
- Filter remote job postings by department to identify companies actively hiring in sales or finance.
- Alert job seekers when new hybrid or fully remote positions match specific title keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ats-jobs/remote-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Industry: ai, fintech, cloud_infra, saas_dev, consumer_social or biotech_autonomy. Reads well-known employers of that industry; the default is ai, or all of them in employers. salary_benchmarks takes only ai, fintech, saas_dev and biotech_autonomy. |
| `companies` | string | No | Employers to read, as an array or a comma-separated string of up to 6, or 8 in compare_companies, such as greenhouse:stripe,ashby:linear; board links work too. A name without a system is read as Greenhouse. Leave out category when you use it. |
| `department` | string | No | Words of the department, such as Engineering; part of the name works. Greenhouse lists carry no department, so it works only for Ashby, Lever and Workable boards. |
| `keyword` | string | No | Words to match, up to 100 characters, taken literally: intern also finds International. Jobs are matched on title, department and location; employers matches the employer name. |
| `page_token` | string | No | Page token. Leave it out for the first page, then pass back the previous response's next_page_token exactly as received, with the other parameters unchanged. Each page is one call; the last page has no next_page_token. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "remote_jobs",
  "count": 20,
  "next_page_token": "pt1.7Fwnza2D1sibRHLSoCnZOmHYLZpH4htHLSZ5VccQZO6qxtTdaRdNaODXlGPtJ8crvo1KXqF8fxh9w3pWHiO1dyonLz2KBN6391KF6MBJ4cyJ6njon6QQ6xH_H5yFzIaEWeXSJbmGp3puzQv0CyOH_qLvR...",
  "pagination": {
    "has_more": true,
    "page": 1,
    "stop_reason": null
  },
  "platform": "ats_jobs",
  "results": [
    {
      "apply_url": "https://jobs.ashbyhq.com/Perplexity/e0a58c4c-aabe-47c5-b5da-d5ce9ee657c2/application",
      "ats": "ashby",
      "collected_at": "2026-12-27T18:12:24+00:00",
      "company": "perplexity",
      "company_name": "Perplexity AI",
      "compensation_summary": "$250K – $350K • Offers Equity",
      "department": "Finance",
      "employment_type": "FullTime",
      "is_remote": true,
      "job_id": "e0a58c4c-aabe-47c5-b5da-d5ce9ee657c2",
      "location": "San Francisco",
      "platform": "ats_jobs",
      "published_at": "2026-12-26T23:09:57.263000+00:00",
      "rank": 1,
      "salary_currency": "USD",
      "salary_max": 350000,
      "salary_min": 250000,
      "team": "Finance",
      "title": "AI Insights Lead",
      "total_count": 688,
      "updated_at": "2026-12-26T23:09:57.263000+00:00",
      "url": "https://jobs.ashbyhq.com/Perplexity/e0a58c4c-aabe-47c5-b5da-d5ce9ee657c2",
      "workplace_type": "hybrid"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].title` | Job title of the listing. |
| `results[].company_name` | Name of the employer listing the position. |
| `results[].workplace_type` | Workplace arrangement indicating remote or hybrid status. |
| `results[].department` | Department or team associated with the job listing. |
| `results[].salary_min` | Minimum base salary figure when compensation data is available. |
| `results[].salary_max` | Maximum base salary figure when compensation data is available. |
| `results[].salary_currency` | Three-letter currency code for the reported salary numbers. |
| `results[].url` | Web address of the position on the career board. |
| `results[].apply_url` | Direct link to the job application form. |
| `next_page_token` | Token to pass in subsequent requests to retrieve the next page of results. |

### Notes

- Up to 6 employers can be passed in companies using the ats:name format or direct board links; if omitted, defaults to well-known employers in the selected category.
- Keyword and department filters perform literal partial string matching across listing attributes.
- Greenhouse and Workable listings do not include salary numbers, and Greenhouse listings lack department names.
- Pagination proceeds by passing next_page_token as page_token in the next request while keeping other parameters identical.

### Pricing

$0.016791 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ats-jobs/remote-jobs.json`](../../../catalog/models/ats-jobs/remote-jobs.json) · Store page: https://www.sandbase.ai/model/ats-jobs/remote-jobs
