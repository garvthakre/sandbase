# JazzHR job boards (applytojob.com) List Jobs API: pricing, parameters and code examples

`applytojob/list-jobs` · data API · JazzHR job boards (applytojob.com) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jazzhr-job-boards-applytojob-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=applytojob%2Flist-jobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here with an employer subdomain (the <employer> in <employer>.applytojob.com) or a pasted board URL to enumerate openings with job_id, title, location, department and the public job URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=applytojob%2Flist-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=applytojob%2Flist-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "applytojob/list-jobs", "employer": "easeinc"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('applytojob/list-jobs', {'employer': 'easeinc'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("applytojob/list-jobs", {
  "employer": "easeinc"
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
	result, err := c.Run(ctx, "applytojob/list-jobs", sandbase.Params{
		"employer": "easeinc",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/applytojob/list-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted board URL on <employer>.applytojob.com (e.g. https://vireohealth.applytojob.com/apply/ or .../apply/jobs). Exactly one of employer or url. Pattern: ^https?://.  |
| `page` | number |  | 1-based page over the (filtered) list; pass next_page back here.  |
| `keyword` | string |  | Case-insensitive substring matched against title, location and department by this program (the board page has no filter). Whitespace-only is rejected.  |
| `employer` | string |  | The employer's JazzHR subdomain: the <employer> in https://<employer>.applytojob.com/apply/ (e.g. vireohealth, easeinc). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$.  |
| `per_page` | number |  | Items per page.  |

## Details

Returns all active job listings from an employer's public JazzHR career board along with metadata like company name, site URL, and department categories. It requires either the employer's subdomain or a full applytojob.com board URL, and supports optional client-side keyword filtering and pagination.

### Use cases

- Scrape all current job openings for a company hosted on JazzHR using just their subdomain.
- Extract unique job IDs and applytojob.com posting URLs to feed into individual job detail pipelines.
- Filter an employer's job listings locally by title, department, or location keyword.
- Monitor employer metadata changes such as their primary website URL or department groupings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/applytojob/list-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"employer": "easeinc"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `employer` | string | No | The employer's JazzHR subdomain: the <employer> in https://<employer>.applytojob.com/apply/ (e.g. vireohealth, easeinc). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `keyword` | string | No | Case-insensitive substring matched against title, location and department by this program (the board page has no filter). Whitespace-only is rejected. |
| `page` | number | No | 1-based page over the (filtered) list; pass next_page back here. |
| `per_page` | number | No | Items per page. |
| `url` | string | No | A pasted board URL on <employer>.applytojob.com (e.g. https://vireohealth.applytojob.com/apply/ or .../apply/jobs). Exactly one of employer or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_url": "https://easeinc.applytojob.com/apply/",
  "count": 1,
  "departments": [],
  "employer": "easeinc",
  "employer_name": "Ease Inc",
  "employer_site": "http://www.ease.io",
  "items": [
    {
      "department": null,
      "job_id": "vMHpWDZa3l",
      "location": "Remote",
      "title": "Account Executive",
      "url": "https://easeinc.applytojob.com/apply/vMHpWDZa3l"
    }
  ],
  "keyword": null,
  "matched": 1,
  "next_page": null,
  "observed_at_ms": 1798442036880,
  "page": 1,
  "per_page": 50,
  "source": "applytojob.com",
  "source_url": "https://easeinc.applytojob.com/apply/",
  "total": 1,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `employer` | The JazzHR employer subdomain extracted from the board URL. |
| `employer_name` | The public display name of the hiring organization. |
| `employer_site` | The external website URL specified by the employer. |
| `items[].job_id` | Unique alphanumeric identifier for the specific job listing. |
| `items[].title` | The role title for the open position. |
| `items[].location` | The stated geographic location or remote status for the role. |
| `items[].department` | The department name under which the job is grouped, or null if uncategorized. |
| `items[].url` | The direct public URL to view and apply for the listing. |
| `next_page` | The 1-based page number to fetch the next set of results, or null if on the final page. |

### Notes

- Provide exactly one of 'employer' or 'url' in the request; providing both or neither will fail.
- Pagination is 1-based; pass the value returned in 'next_page' back as 'page' to fetch subsequent results.
- The 'keyword' parameter performs a case-insensitive substring search across title, location, and department fields.
- To view full job descriptions and requirements for a discovered 'job_id', use [applytojob/get-job](get-job.md), or use [applytojob/search-jobs](search-jobs.md) for native server-side board filters.
- Data comes from JazzHR job boards (applytojob.com) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/applytojob/list-jobs.json`](../../../catalog/models/applytojob/list-jobs.json) · Store page: https://www.sandbase.ai/model/applytojob/list-jobs
