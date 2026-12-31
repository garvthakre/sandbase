# Workable Employer Discovery API: pricing, parameters and code examples

`workable/search` · data API · Workable · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/workable.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=workable%2Fsearch#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovery across employers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=workable%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=workable%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "workable/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('workable/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("workable/search", {});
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
	result, err := c.Run(ctx, "workable/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/workable/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Keywords matched against title and description.  |
| `cursor` | string |  | next_cursor from the previous page; return the same filters with it.  |
| `location` | string |  | City, region or country as typed on the board.  |
| `day_range` | number |  | Only postings from the last 1, 7 or 30 days.  |
| `workplace` | array |  | Workplace.  |
| `experience` | array |  | Experience.  |
| `employment_type` | array |  | Employment type.  |

## Details

Returns a paginated list of public job postings across all employers listed on the Workable job board. It accepts filter parameters including keyword queries, location text, workplace arrangement, employment type, experience level, and posting recency.

### Use cases

- Aggregating newly published job opportunities across multiple employers for a specialized job board.
- Tracking regional hiring trends over 1, 7, or 30-day windows.
- Finding on-site or remote roles filtered by specific employment types and experience levels.
- Discovering job listing URLs to queue for full text and requirements extraction.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/workable/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from the previous page; return the same filters with it. |
| `day_range` | number | No | Only postings from the last 1, 7 or 30 days. |
| `employment_type` | array<string> | No | Employment type. |
| `experience` | array<string> | No | Experience. |
| `location` | string | No | City, region or country as typed on the board. |
| `query` | string | No | Keywords matched against title and description. |
| `workplace` | array<string> | No | Workplace. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "company": {
        "id": "02b8ecbf-46d5-4891-b7d9-cf0860a24171",
        "logo_url": "https://workablehr.s3.amazonaws.com/uploads/account/logo/509281/logo",
        "name": "Dawn Aerospace",
        "url": "https://jobs.workable.com/company/1kuSAhMjBptxb5WVbg9dBB/jobs-at-dawn-aerospace",
        "website": "http://www.dawnaerospace.com"
      },
      "created_at": "2026-12-12T22:22:18.979Z",
      "employment_type": "Full-time",
      "id": "7ebead69-4c03-4994-9946-e8d193dda267",
      "is_featured": true,
      "language": "en",
      "location": {
        "city": "Christchurch",
        "country": "New Zealand",
        "region": "Canterbury Region"
      },
      "locations": [
        "Christchurch, Canterbury Region, New Zealand"
      ],
      "state": "published",
      "title": "Talent Acquisition Specialist",
      "updated_at": "2026-12-12T22:22:18.979Z",
      "url": "https://jobs.workable.com/view/gDKWqLabkK73jaBGhxweHH/talent-acquisition-specialist-in-christchurch-at-dawn-aerospace",
      "workplace": "on_site"
    }
  ],
  "next_cursor": "eyJzZWFyY2hBdCI6IjIwMjYtMTItMTNUMDg6NTk6NTkuOTk5WiIsIm9mZnNldCI6WzEuNSwxNzk5Mjc5MTMxMjkwLDE3NzEzNTE1MDM3NjgsImQ3MTJjNzg4LTVmYWQtNGE0Zi1iN2U3LWM4YmE2ZjJiYmU2O...",
  "observed_at_ms": 1797150633544,
  "source": "workable.com",
  "terms_url": "https://www.workable.com/terms",
  "total": 174603
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].id` | Unique UUID identifying the job posting. |
| `items[].title` | Job title as published on the board. |
| `items[].company.name` | Name of the hiring company. |
| `items[].location.city` | City name where the role is based. |
| `items[].workplace` | Workplace arrangement setting, such as on_site. |
| `items[].created_at` | ISO 8601 UTC timestamp indicating when the job was first posted. |
| `items[].url` | Direct URL to view the job posting on jobs.workable.com. |
| `next_cursor` | Opaque pagination token to supply in subsequent requests. |
| `total` | Total count of job postings matching the query across all pages. |

### Notes

- Each page returns up to 20 postings; provide the returned next_cursor as cursor with identical query filters to retrieve the next page.
- The day_range parameter restricts results to jobs posted within the last 1, 7, or 30 days.
- To view full job descriptions and application details, query [workable/board-job](board-job.md) with the specific job reference.
- Data comes from Workable and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/workable/search.json`](../../../catalog/models/workable/search.json) · Store page: https://www.sandbase.ai/model/workable/search
