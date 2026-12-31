# Himalayas Remote Jobs Recent Postings API: pricing, parameters and code examples

`himalayas/list-jobs` · data API · Himalayas Remote Jobs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/himalayas-remote-jobs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=himalayas%2Flist-jobs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing recent remote jobs on Himalayas with cursor pagination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=himalayas%2Flist-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=himalayas%2Flist-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "himalayas/list-jobs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('himalayas/list-jobs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("himalayas/list-jobs", {});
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
	result, err := c.Run(ctx, "himalayas/list-jobs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/himalayas/list-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Number of jobs per page (default 20, max 20).  |
| `continuation` | string |  | Opaque next_cursor token from a previous list_jobs page.  |

## Details

This API retrieves a paginated feed of the latest remote job listings from Himalayas. Each listing includes role metadata, company details, location and timezone restrictions, and compensation ranges when provided. It accepts an optional pagination cursor and a page limit of up to 20 jobs.

### Use cases

- Ingesting newly published remote job listings into a job aggregator database.
- Monitoring salary and compensation trends across remote job categories.
- Filtering newly posted remote roles based on country and timezone compatibility.
- Tracking remote hiring volumes and open positions across specific companies.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/himalayas/list-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque next_cursor token from a previous list_jobs page. |
| `limit` | number | No | Number of jobs per page (default 20, max 20). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "application_link": "https://himalayas.app/companies/relm-insurance/jobs/reserving-capital-analyst?utm_source=api",
      "categories": [
        "Reserving-and-Capital-Analyst"
      ],
      "company_logo": "https://cdn-images.himalayas.app/kvwyw5uzv8aaae2h2p9ow8vxt409",
      "company_name": "Relm Insurance",
      "company_slug": "relm-insurance",
      "currency": null,
      "description_html": "<h3>WHO WE ARE:</h3><p>Relm is a specialty insurer built for businesses shaping the future.<br>We work with companies operating across digital assets and Web...",
      "employment_type": "Full Time",
      "excerpt": "WHO WE ARE: Relm is a specialty insurer built for businesses shaping the future.",
      "expiry_date": 1803618231,
      "guid": "https://himalayas.app/companies/relm-insurance/jobs/reserving-capital-analyst",
      "location_restrictions": [
        "Argentina"
      ],
      "max_salary": null,
      "min_salary": null,
      "parent_categories": [],
      "pub_date": 1798434231,
      "salary_period": "annual",
      "seniority": [
        "Senior"
      ],
      "timezone_restrictions": [
        -3
      ],
      "title": "Reserving & Capital Analyst"
    }
  ],
  "limit": 20,
  "next_cursor": "MjAyNi0xMi0yOFQwNDowNToyMi40MTkxMjlafDI2NzI0OTE",
  "source_url": "https://himalayas.app/jobs/api?limit=20",
  "total_count": 125811,
  "updated_at": 1798434231
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].title` | The job title for the remote posting. |
| `items[].company_name` | The name of the hiring company. |
| `items[].application_link` | The URL directing candidates to the job application page. |
| `items[].location_restrictions[]` | Eligible countries or regions for candidate residency. |
| `items[].timezone_restrictions[]` | Acceptable candidate timezone offsets relative to UTC in hours (e.g., -5, -7). |
| `items[].min_salary` | The minimum stated salary for the role, or null if not provided. |
| `items[].currency` | The three-letter currency code for the stated compensation (e.g., CAD), or null if not provided. |
| `items[].pub_date` | The listing publication time as a Unix timestamp in seconds. |
| `next_cursor` | An opaque string token passed to the continuation parameter to retrieve the next page of results. |
| `total_count` | The total number of available job listings in the index. |

### Notes

- Pagination uses cursor tokens: pass the value from next_cursor into the continuation parameter on subsequent requests.
- The limit parameter controls page size and accepts a maximum value of 20 (defaults to 20).
- To find listings using keyword searches or role filters instead of the chronological feed, use [himalayas/search-jobs](search-jobs.md).
- Data comes from Himalayas Remote Jobs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/himalayas/list-jobs.json`](../../../catalog/models/himalayas/list-jobs.json) · Store page: https://www.sandbase.ai/model/himalayas/list-jobs
