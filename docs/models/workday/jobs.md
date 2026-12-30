# Workday Job Postings API: pricing, parameters and code examples

`workday/jobs` · data API · Workday · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/workday.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=workday%2Fjobs#inspect)

**Price:** variable (reference: $0.0008) · **Modes:** sync

List open job postings from a company's Workday career site using its portal URL and optional keyword filters.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0008**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=workday%2Fjobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=workday%2Fjobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "workday/jobs", "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('workday/jobs', {'url': 'https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("workday/jobs", {
  "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite"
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
	result, err := c.Run(ctx, "workday/jobs", sandbase.Params{
		"url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/workday/jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | The company's Workday careers site link, for example https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite or https://intel.wd1.myworkdayjobs.com/en-US/External. Links on myworkdaysite.com are not supported.  |
| `limit` | integer |  | Jobs per page (1-20, default 20). range 1–20 |
| `query` | string |  | Keep only jobs matching these keywords, for example software. Omit for every open job.  |
| `cursor` | string |  | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page; pass it to fetch the next page of jobs.  |

## Details

This API returns active job listings from an external Workday career portal, including position titles, requisition IDs, locations, and posting dates. It requires the target company's Workday jobs URL and accepts optional keyword queries and page limits. Results include pagination tokens to retrieve further pages of listings.

### Use cases

- Track new job openings at target enterprise employers for recruitment research.
- Aggregate corporate vacancies into a centralized industry job board.
- Monitor hiring volume and role requirements across competitive organizations.
- Alert candidates when openings matching specific skill keywords appear on an employer site.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/workday/jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite", "limit": 5, "query": "software"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | The company's Workday careers site link, for example https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite or https://intel.wd1.myworkdayjobs.com/en-US/External. Links on myworkdaysite.com are not supported. |
| `limit` | integer | No | Jobs per page (1-20, default 20). |
| `query` | string | No | Keep only jobs matching these keywords, for example software. Omit for every open job. |
| `cursor` | string | No | Opaque pagination cursor from a previous response's nextCursor. Omit for the first page; pass it to fetch the next page of jobs. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "items": [
      {
        "id": "JR2022248",
        "location": "2 Locations",
        "postedText": "Posted 30+ Days Ago",
        "title": "Software Architect",
        "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/Israel-Yokneam/Software-Architect_JR2022248"
      }
    ],
    "nextCursor": "cur_SA5liXjJv8E62GSSV61R1g"
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | Indicates whether the career portal was located and queried successfully. |
| `data.items[]` | List of job postings returned for the search. |
| `data.items[].id` | Unique requisition identifier assigned to the job listing. |
| `data.items[].title` | Title of the open position. |
| `data.items[].location` | Geographic location or location summary for the position. |
| `data.items[].postedText` | Relative age of the job posting. |
| `data.items[].url` | Direct link to the job application page on Workday. |
| `data.nextCursor` | Pagination token used to fetch the next page of job postings. |

### Notes

- Input URLs must target myworkdayjobs.com domains; myworkdaysite.com addresses are not supported.
- The limit parameter controls batch size and accepts values from 1 to 20.
- Pagination requires passing the nextCursor string into the cursor parameter of consecutive requests.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0008 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/workday/jobs.json`](../../../catalog/models/workday/jobs.json) · Store page: https://www.sandbase.ai/model/workday/jobs
