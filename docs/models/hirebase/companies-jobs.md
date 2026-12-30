# Hirebase Companies Jobs API: pricing, parameters and code examples

`hirebase/companies-jobs` · data API · Hirebase · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hirebase.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hirebase%2Fcompanies-jobs#inspect)

**Price:** variable (reference: $0.4) · **Modes:** sync

List one company's open jobs from its Hirebase slug, optionally by category or source board.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.4)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fcompanies-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hirebase%2Fcompanies-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

Replace `<company_slug>` with your own values before running any example. Keep the surrounding JSON structure.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hirebase/companies-jobs", "company_slug": "<company_slug>"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hirebase/companies-jobs', {'company_slug': '<company_slug>'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hirebase/companies-jobs", {
  "company_slug": "<company_slug>"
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
	result, err := c.Run(ctx, "hirebase/companies-jobs", sandbase.Params{
		"company_slug": "<company_slug>",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hirebase/companies-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, from 1. Pages can overlap; deduplicate by _id.  |
| `limit` | number |  | Jobs per page, 1 to 100. Defaults to 10. Each job returned costs 2 credits.  |
| `job_board` | string |  | Only jobs from this source board, lowercase such as greenhouse or lever.  |
| `company_slug` | string | yes | Hirebase company slug, from companies/search.  |
| `job_category` | string |  | Only jobs in this Hirebase job category, one of the job_category names of jobs/search written exactly, such as Engineering Jobs.  |

## Details

This API returns active job listings and available job categories for an organization using its unique Hirebase slug. It requires a company slug and supports optional parameters to filter by category or job board, as well as page and limit controls for pagination.

### Use cases

- Displaying current job openings on a dedicated company profile page.
- Monitoring hiring activity and open roles for specific target companies.
- Filtering a company's open roles by department or source ATS platform like Greenhouse or Lever.
- Syncing an organization's active vacancies into an external candidate tracking or recruiting system.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hirebase/companies-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company_slug": "<company_slug>"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company_slug` | string | Yes | Hirebase company slug, from companies/search. |
| `job_category` | string | No | Only jobs in this Hirebase job category, one of the job_category names of jobs/search written exactly, such as Engineering Jobs. |
| `job_board` | string | No | Only jobs from this source board, lowercase such as greenhouse or lever. |
| `page` | number | No | Page number, from 1. Pages can overlap; deduplicate by _id. |
| `limit` | number | No | Jobs per page, 1 to 100. Defaults to 10. Each job returned costs 2 credits. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "job_categories": [],
  "jobs": [],
  "limit": 10,
  "page": 1,
  "total_count": 0,
  "total_pages": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `limit` | Number of job listings requested per page, ranging from 1 to 100. |
| `page` | The current results page number, starting at 1. |
| `total_count` | Total count of active job postings matching the query. |
| `total_pages` | Total number of pages available based on the total count and limit. |

### Notes

- The required `company_slug` can be retrieved via [hirebase/companies-search](companies-search.md).
- Filter strings require exact formats: `job_board` expects lowercase names like `greenhouse` or `lever`, while `job_category` expects exact category names such as `Engineering Jobs`.
- The `limit` parameter accepts values from 1 to 100 and defaults to 10.
- Paging begins at 1 and consecutive pages can overlap; deduplicate items using each job's `_id`.
- Data comes from Hirebase and is returned as the source publishes it.

### Pricing

$0.4 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hirebase/companies-jobs.json`](../../../catalog/models/hirebase/companies-jobs.json) · Store page: https://www.sandbase.ai/model/hirebase/companies-jobs
