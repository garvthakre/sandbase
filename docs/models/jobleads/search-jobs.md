# JobLeads Search Jobs API: pricing, parameters and code examples

`jobleads/search-jobs` · data API · JobLeads · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jobleads.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jobleads%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search JobLeads for job listings by keyword, location, and country code. Get up to 10 results with job IDs, titles, locations, and salary estimates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jobleads%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jobleads%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jobleads/search-jobs", "country": "us", "keyword": "Data Analyst", "location": "Chicago"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jobleads/search-jobs', {'country': 'us', 'keyword': 'Data Analyst', 'location': 'Chicago'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jobleads/search-jobs", {
  "country": "us",
  "keyword": "Data Analyst",
  "location": "Chicago"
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
	result, err := c.Run(ctx, "jobleads/search-jobs", sandbase.Params{
		"country": "us",
		"keyword": "Data Analyst",
		"location": "Chicago",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jobleads/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `country` | string |  | Country site to search (default us).  |
| `keyword` | string |  | Job title or keyword, e.g. 'Data Analyst'.  |
| `location` | string |  | City, region or zip code, e.g. 'Chicago' or 'Glasgow'.  |

## Details

The JobLeads Search Jobs API returns up to 10 job listings from the first results page on JobLeads for a given query. It accepts an optional country code, a job title or keyword, and a location such as a city or region.

### Use cases

- Search for open positions matching specific job titles in a target city.
- Collect job IDs to retrieve full posting details with the get_job endpoint.
- Track recently posted jobs within a designated geographic region.
- Inspect workplace settings and salary estimates across active openings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jobleads/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "us", "keyword": "Data Analyst", "location": "Chicago"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Country site to search (default us). |
| `keyword` | string | No | Job title or keyword, e.g. 'Data Analyst'. |
| `location` | string | No | City, region or zip code, e.g. 'Chicago' or 'Glasgow'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "heading": "Data Analyst Jobs Chicago",
  "jobs": [
    {
      "benefits": [],
      "company": "ManageXR",
      "date_posted": "2026-12-28",
      "id": "e0b98c193e84b8475eaa4d99c072d00ec",
      "location": "Chicago (IL)",
      "posted_label": "Just now",
      "salary": "USD 140,000 - 200,000",
      "title": "Enterprise Data & AI Solutions Architect | Presales",
      "url": "https://www.jobleads.com/us/job/enterprise-data-ai-solutions-architect-presales--chicago--e0b98c193e84b8475eaa4d99c072d00ec",
      "workplace": "On-site"
    }
  ],
  "observed_at_ms": 1798442030564,
  "query": {
    "country": "us",
    "keyword": "Data Analyst",
    "location": "Chicago"
  },
  "url": "https://www.jobleads.com/us/jobs/l/Chicago/q/Data%20Analyst"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of job listings returned in the response, up to 10. |
| `jobs[].id` | The unique identifier for the job listing. |
| `jobs[].title` | The position title for the job listing. |
| `jobs[].company` | The name of the company offering the position. |
| `jobs[].location` | The city, state, or region where the job is located. |
| `jobs[].workplace` | The work arrangement for the role, such as On-site or Hybrid. |
| `jobs[].salary` | The posted salary range and currency as a display string. |
| `jobs[].date_posted` | The publication date of the listing in YYYY-MM-DD format. |
| `jobs[].benefits` | A list of perk and benefit labels associated with the job posting. |

### Notes

- Results are limited to the first page (up to 10 jobs), and pagination is not supported.
- JobLeads fills search results with closest matches when exact matches are unavailable, so verify job titles for accuracy with unusual keywords.
- Pass a returned job ID to [jobleads/get-job](get-job.md) to fetch full job descriptions and details.
- Data comes from JobLeads and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jobleads/search-jobs.json`](../../../catalog/models/jobleads/search-jobs.json) · Store page: https://www.sandbase.ai/model/jobleads/search-jobs
