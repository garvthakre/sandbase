# JazzHR job boards (applytojob.com) Search Jobs API: pricing, parameters and code examples

`applytojob/search-jobs` · data API · JazzHR job boards (applytojob.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jazzhr-job-boards-applytojob-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=applytojob%2Fsearch-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you need JazzHR's own keyword match or a filter by state, city or employment type instead of a substring over titles.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=applytojob%2Fsearch-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=applytojob%2Fsearch-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "applytojob/search-jobs", "employer": "vireohealth", "state": "FL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('applytojob/search-jobs', {'employer': 'vireohealth', 'state': 'FL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("applytojob/search-jobs", {
  "employer": "vireohealth",
  "state": "FL"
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
	result, err := c.Run(ctx, "applytojob/search-jobs", sandbase.Params{
		"employer": "vireohealth",
		"state": "FL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/applytojob/search-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Free-text search passed to JazzHR's search box (matches titles and descriptions). Not combinable with the advanced filters.  |
| `url` | string |  | A pasted board or legacy listing URL on <employer>.applytojob.com; its q / s_* query parameters fill the filters not given explicitly. Exactly one of employer or url. Pattern: ^https?://.  |
| `city` | string |  | Advanced filter: city.  |
| `page` | number |  | 1-based page over the matched rows; pass next_page back here.  |
| `state` | string |  | Advanced filter: two-letter US state or Canadian province code as offered by the board's State select (e.g. FL, ON). Pattern: ^[A-Za-z]{2}$.  |
| `title` | string |  | Advanced filter: job title contains.  |
| `employer` | string |  | The employer's JazzHR subdomain: the <employer> in https://<employer>.applytojob.com/apply/ (e.g. vireohealth, easeinc). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$.  |
| `keywords` | string |  | Advanced filter: keywords (JazzHR's s_keywords field).  |
| `per_page` | number |  | Items per page.  |
| `department` | string |  | Advanced filter: department or business unit.  |
| `employment_type` | string |  | Advanced filter: type of employment, mapped to JazzHR's s_type codes (any=0, full_time=1, part_time=2, part_time_to_full_time=3, temporary=4, temporary_to_full_time=5, contracted=6, contracted_to_full_time=7,…  |

## Details

This API executes server-side searches across a specified employer's JazzHR job board using either general keywords or targeted attribute filters. It accepts an employer subdomain or job board URL along with optional search parameters such as title, department, city, state, and employment type. It returns matching job openings along with board-hidden metadata like the internal unique job code.

### Use cases

- Search an employer's open roles by location filters such as city and state.
- Filter job listings by department or specific employment type codes.
- Perform full-text keyword searches across job titles and descriptions.
- Retrieve internal identifiers such as unique_job_code for matched job listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/applytojob/search-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"employer": "vireohealth", "state": "FL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | Advanced filter: city. |
| `department` | string | No | Advanced filter: department or business unit. |
| `employer` | string | No | The employer's JazzHR subdomain: the <employer> in https://<employer>.applytojob.com/apply/ (e.g. vireohealth, easeinc). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `employment_type` | string | No | Advanced filter: type of employment, mapped to JazzHR's s_type codes (any=0, full_time=1, part_time=2, part_time_to_full_time=3, temporary=4, temporary_to_full_time=5, contracted=6, contracted_to_full_time=7, internship=8, internship_to_full_time=9, volunteer=10, seasonal=11). |
| `keywords` | string | No | Advanced filter: keywords (JazzHR's s_keywords field). |
| `page` | number | No | 1-based page over the matched rows; pass next_page back here. |
| `per_page` | number | No | Items per page. |
| `q` | string | No | Free-text search passed to JazzHR's search box (matches titles and descriptions). Not combinable with the advanced filters. |
| `state` | string | No | Advanced filter: two-letter US state or Canadian province code as offered by the board's State select (e.g. FL, ON). Pattern: ^[A-Za-z]{2}$. |
| `title` | string | No | Advanced filter: job title contains. |
| `url` | string | No | A pasted board or legacy listing URL on <employer>.applytojob.com; its q / s_* query parameters fill the filters not given explicitly. Exactly one of employer or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_url": "https://vireohealth.applytojob.com/apply/",
  "count": 45,
  "employer": "vireohealth",
  "items": [
    {
      "department": "General",
      "job_id": "aPaFcxhNGE",
      "legacy_url": "https://vireohealth.applytojob.com/apply/jobs/details/aPaFcxhNGE",
      "location": "Tampa, FL",
      "title": "AM Packaging Technician",
      "unique_job_code": "job_20261127224344_FIUKM7VNEIMARPZ4",
      "url": "https://vireohealth.applytojob.com/apply/aPaFcxhNGE"
    }
  ],
  "next_page": null,
  "observed_at_ms": 1798442041672,
  "page": 1,
  "per_page": 50,
  "query": {
    "city": null,
    "department": null,
    "employment_type": null,
    "keywords": null,
    "mode": "advanced",
    "q": null,
    "state": "FL",
    "title": null
  },
  "source": "applytojob.com",
  "source_url": "https://vireohealth.applytojob.com/apply/jobs?form_id=advanced_search_jobs&s_title=&s_city=&s_state=FL&s_keywords=&s_type=0&s_department=",
  "total": 45,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board_url` | The root URL of the employer's JazzHR job board. |
| `count` | The number of job listings returned in the current response page. |
| `total` | The total number of job listings matching the query across all pages. |
| `items[].job_id` | The alphanumeric job identifier used in job board URLs and detail endpoints. |
| `items[].unique_job_code` | The internal JazzHR job code not displayed on the public board interface. |
| `items[].location` | The combined city and state or province of the job opening. |
| `items[].legacy_url` | The direct URL to the job listing under the legacy jobs route. |
| `query.mode` | The search mode executed by the backend, such as 'advanced' or free-text. |
| `next_page` | The page index for the next set of results, or null if on the final page. |

### Notes

- You must provide exactly one of 'employer' or 'url'; passing 'q' executes a text search and cannot be combined with advanced filters like 'city' or 'state'.
- Pagination is controlled using 'page' and 'per_page', with 'next_page' indicating if additional results remain.
- Job identifiers from 'items[].job_id' can be passed directly to [applytojob/get-job](get-job.md) or [applytojob/get-application-questions](get-application-questions.md).
- Data comes from JazzHR job boards (applytojob.com) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/applytojob/search-jobs.json`](../../../catalog/models/applytojob/search-jobs.json) · Store page: https://www.sandbase.ai/model/applytojob/search-jobs
