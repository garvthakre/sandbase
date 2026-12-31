# BambooHR Careers Job Openings API: pricing, parameters and code examples

`bamboohr/list-jobs` · data API · BambooHR Careers · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bamboohr-careers.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bamboohr%2Flist-jobs#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing or searching open jobs on a company's <company>.bamboohr.com/careers board.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bamboohr%2Flist-jobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bamboohr%2Flist-jobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bamboohr/list-jobs", "company": "armstrongfluidtechnology"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bamboohr/list-jobs', {'company': 'armstrongfluidtechnology'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bamboohr/list-jobs", {
  "company": "armstrongfluidtechnology"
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
	result, err := c.Run(ctx, "bamboohr/list-jobs", sandbase.Params{
		"company": "armstrongfluidtechnology",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bamboohr/list-jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum jobs to return per page (default 50).  |
| `query` | string |  | Case-insensitive substring filter on job title or department.  |
| `offset` | number |  | Zero-based offset into matching jobs (default 0).  |
| `company` | string | yes | Employer's BambooHR subdomain slug (e.g. armstrongfluidtechnology for armstrongfluidtechnology.bamboohr.com). Pattern: ^[a-zA-Z0-9][a-zA-Z0-9-]{0,62}$.  |
| `location` | string |  | Case-insensitive substring filter on city, state, or country.  |
| `department` | string |  | Case-insensitive substring filter on department name.  |
| `continuation` | string |  | Opaque offset cursor returned by a previous page.  |

## Details

This API returns a list of active job postings published on an employer's BambooHR careers page. It requires the company's BambooHR subdomain slug as an input, with optional filters for department, location, and search keywords.

### Use cases

- Aggregating open job listings from specific employers onto a niche job board.
- Monitoring open headcount across target companies by department or role.
- Filtering open positions at an employer by city, state, or country.
- Collecting job IDs to fetch full descriptions with [bamboohr/get-job](get-job.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bamboohr/list-jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "armstrongfluidtechnology"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | Yes | Employer's BambooHR subdomain slug (e.g. armstrongfluidtechnology for armstrongfluidtechnology.bamboohr.com). Pattern: ^[a-zA-Z0-9][a-zA-Z0-9-]{0,62}$. |
| `continuation` | string | No | Opaque offset cursor returned by a previous page. |
| `department` | string | No | Case-insensitive substring filter on department name. |
| `limit` | number | No | Maximum jobs to return per page (default 50). |
| `location` | string | No | Case-insensitive substring filter on city, state, or country. |
| `offset` | number | No | Zero-based offset into matching jobs (default 0). |
| `query` | string | No | Case-insensitive substring filter on job title or department. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_total": 165,
  "company": "armstrongfluidtechnology",
  "items": [
    {
      "city": "Bengaluru",
      "country": null,
      "department": "Sales Support",
      "department_id": "21275",
      "employment_status": "Full-Time Permanent",
      "id": "406",
      "is_remote": null,
      "location_type": "0",
      "state": "Karnataka",
      "title": "Graduate Engineer Trainee, Sales Support",
      "url": "https://armstrongfluidtechnology.bamboohr.com/careers/406"
    }
  ],
  "limit": 50,
  "offset": 0,
  "source_url": "https://armstrongfluidtechnology.bamboohr.com/careers/list",
  "total_matching": 165
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board_total` | Total count of active job postings published on the company's career board. |
| `total_matching` | Total count of job postings matching the query and filter parameters. |
| `items[].id` | Unique string identifier for the job opening. |
| `items[].title` | Official job title for the open position. |
| `items[].department` | Name of the organizational department offering the role. |
| `items[].employment_status` | Work schedule and contract classification, such as 'Full-Time Permanent'. |
| `items[].city` | City where the role is based, or null if not specified. |
| `items[].state` | State, province, or region where the role is based, or null if not specified. |
| `items[].url` | Direct URL to view and apply for the job on BambooHR. |

### Notes

- The `company` parameter must be the subdomain slug rather than a full URL (e.g., 'armstrongfluidtechnology' for 'armstrongfluidtechnology.bamboohr.com').
- Pagination defaults to 50 items per page and can be advanced using either the numerical `offset` parameter or the `continuation` cursor token.
- Text filters (`department`, `location`, and `query`) perform case-insensitive substring matching against existing postings.
- Data comes from BambooHR Careers and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bamboohr/list-jobs.json`](../../../catalog/models/bamboohr/list-jobs.json) · Store page: https://www.sandbase.ai/model/bamboohr/list-jobs
