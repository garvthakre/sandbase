# Remotive remote jobs Search Jobs API: pricing, parameters and code examples

`remotive/search-jobs` · data API · Remotive remote jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/remotive-remote-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=remotive%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To list Remotive's latest public remote jobs, optionally narrowed by keyword, category, company, candidate location or job type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=remotive%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=remotive%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "remotive/search-jobs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('remotive/search-jobs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("remotive/search-jobs", {});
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
	result, err := c.Run(ctx, "remotive/search-jobs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/remotive/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Return at most this many matching jobs (default: all matches).  |
| `search` | string |  | Case-insensitive substring matched against the job title and plain-text description.  |
| `category` | string |  | Remotive category slug or name (e.g. software-development, Marketing, data). An unknown category fails with not_found; list them with categories.  |
| `job_type` | string |  | Exact Remotive job type.  |
| `location` | string |  | Case-insensitive substring of candidate_required_location (e.g. USA, Europe). Jobs open to anyone say Worldwide; search for that separately.  |
| `company_name` | string |  | Case-insensitive substring of the company name.  |
| `include_html` | boolean |  | Also return description_html (the raw HTML, often 5-30 KB per job).  |

## Details

Returns recent remote job listings from Remotive's public feed, including job titles, descriptions, candidate locations, and URLs. It accepts optional filter parameters such as search keywords, category, company name, location, job type, and a result limit. All filters are applied locally to the latest feed of roughly 10 available listings.

### Use cases

- Display a widget of the latest remote software engineering openings on a community board.
- Monitor newly posted remote positions by filtering for specific company names or skills.
- Filter recent remote listings by candidate location eligibility like USA or Worldwide.
- Aggregate recent job listings with explicit salary ranges for compensation tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/remotive/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Remotive category slug or name (e.g. software-development, Marketing, data). An unknown category fails with not_found; list them with categories. |
| `company_name` | string | No | Case-insensitive substring of the company name. |
| `include_html` | boolean | No | Also return description_html (the raw HTML, often 5-30 KB per job). |
| `job_type` | string | No | Exact Remotive job type. |
| `limit` | number | No | Return at most this many matching jobs (default: all matches). |
| `location` | string | No | Case-insensitive substring of candidate_required_location (e.g. USA, Europe). Jobs open to anyone say Worldwide; search for that separately. |
| `search` | string | No | Case-insensitive substring matched against the job title and plain-text description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": {
    "notice": "Jobs come from Remotive (https://remotive.com) through its public API. Remotive's terms require linking each job back to its Remotive url and naming Remotive...",
    "source": "Remotive",
    "url": "https://remotive.com"
  },
  "count": 11,
  "feed_job_count": 11,
  "feed_total_job_count": 11,
  "filtering": "Remotive's public API currently returns one fixed feed of about 10 jobs and ignores its search, category, company_name and limit parameters; this program for...",
  "filters": {
    "category": null,
    "category_slug": null,
    "company_name": null,
    "job_type": null,
    "limit": null,
    "location": null,
    "search": null
  },
  "jobs": [
    {
      "candidate_required_location": "USA, Canada, South Africa, Morocco, Europe, APAC, Latin America (LATAM), Western Asia (Middle East)",
      "category": "Software Development",
      "category_slug": "software-development",
      "company_logo_url": "https://remotive.com/job/2091138/logo",
      "company_name": "Lemon.io",
      "description_html": null,
      "description_text": "Lemon.io helps companies in the US and Europe hire experienced engineers, from funded startups to teams like Klarna, Retool, and Pinterest. We’ve been doing ...",
      "id": 2091138,
      "job_type": "full_time",
      "publication_date": "2026-12-18T17:17:18",
      "salary": null,
      "tags": [
        ".Net"
      ],
      "title": "Senior React Full-stack Developer",
      "url": "https://remotive.com/remote-jobs/software-development/senior-react-full-stack-developer-2091138"
    }
  ],
  "matched": 11,
  "observed_at_ms": 1798441354386,
  "source_url": "https://remotive.com/api/remote-jobs"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of job listings returned in the current response. |
| `jobs[].id` | The unique integer identifier assigned to the job listing by Remotive. |
| `jobs[].title` | The job title as published by the hiring company. |
| `jobs[].company_name` | The name of the hiring organization. |
| `jobs[].candidate_required_location` | Comma-separated geographic regions or countries where applicants must reside. |
| `jobs[].job_type` | Employment arrangement type, such as full_time. |
| `jobs[].salary` | Compensation range string as stated by the employer, or null if not provided. |
| `jobs[].tags[]` | Keyword labels representing required technologies, skills, or job domains. |
| `jobs[].publication_date` | The posting timestamp in ISO 8601 format (YYYY-MM-DDTHH:MM:SS). |
| `jobs[].url` | The public web link pointing directly to the job listing on Remotive. |

### Notes

- Searches and filters evaluate only against the public feed of approximately 10 recent listings, rather than the complete Remotive database.
- Unknown category values will return a not_found error; valid slugs can be looked up using [remotive/categories](categories.md).
- Setting include_html to true populates description_html, which adds 5 to 30 KB of raw HTML markup per listing.
- Upstream rate limits restrict calls to a maximum of 2 requests per minute and 4 requests per day.
- Data comes from Remotive remote jobs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/remotive/search-jobs.json`](../../../catalog/models/remotive/search-jobs.json) · Store page: https://www.sandbase.ai/model/remotive/search-jobs
