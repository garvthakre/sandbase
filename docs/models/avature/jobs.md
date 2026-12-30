# Avature career portals Jobs API: pricing, parameters and code examples

`avature/jobs` · data API · Avature career portals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/avature-career-portals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=avature%2Fjobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use this to enumerate or keyword-search open roles on an Avature portal.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=avature%2Fjobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=avature%2Fjobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "avature/jobs", "tenant": "uclahealth"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('avature/jobs', {'tenant': 'uclahealth'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("avature/jobs", {
  "tenant": "uclahealth"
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
	result, err := c.Run(ctx, "avature/jobs", sandbase.Params{
		"tenant": "uclahealth",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/avature/jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted Avature SearchJobs URL. Exactly one of tenant or url. Pattern: ^https?://.  |
| `query` | string |  | Optional keyword search passed in the SearchJobs/<query> path segment (e.g. nurse, engineer).  |
| `offset` | number |  | 0-based jobOffset for pagination; pass next_offset back here.  |
| `tenant` | string |  | The employer's Avature subdomain label (e.g. uclahealth, bloomberg, maximus). Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`.  |
| `per_page` | number |  | Requested jobRecordsPerPage (1 to 100; note some portals enforce their own fixed page size).  |
| `portal_path` | string |  | Portal URL path segment under the tenant host (defaults to careers). Omit when passing url. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$.  |

## Details

This API lists and searches open job postings hosted on an employer's Avature career portal. It requires either the employer's Avature tenant subdomain or a direct portal search URL, with optional parameters for keywords, pagination offset, and results per page. It returns a collection of structured job summary cards alongside pagination counters and total match counts.

### Use cases

- Enumerate all active job postings for a specific employer using Avature.
- Search an employer's portal for open roles matching specific keywords like nurse or engineer.
- Monitor company hiring volume and department growth by tracking total results and new listings over time.
- Collect job identifiers and URLs to feed downstream ingestion pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/avature/jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tenant": "uclahealth"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offset` | number | No | 0-based jobOffset for pagination; pass next_offset back here. |
| `per_page` | number | No | Requested jobRecordsPerPage (1 to 100; note some portals enforce their own fixed page size). |
| `portal_path` | string | No | Portal URL path segment under the tenant host (defaults to careers). Omit when passing url. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$. |
| `query` | string | No | Optional keyword search passed in the SearchJobs/<query> path segment (e.g. nurse, engineer). |
| `tenant` | string | No | The employer's Avature subdomain label (e.g. uclahealth, bloomberg, maximus). Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`. |
| `url` | string | No | A pasted Avature SearchJobs URL. Exactly one of tenant or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "items": [
    {
      "category": "Clerical/Administrative",
      "id": "34681",
      "location": "Torrance, CA, USA",
      "posted_date": "12/23/2026",
      "reference": "Ref #34595",
      "snippet": null,
      "title": "Front Office Admin Support- Torrance Skypark Primary & Specialty",
      "url": "https://uclahealth.avature.net/careers/JobDetail/Front-Office-Admin-Support-Torrance-Skypark-Primary-Specialty/34681"
    }
  ],
  "next_offset": 6,
  "observed_at_ms": 1798476591973,
  "offset": 0,
  "per_page": 12,
  "portal_path": "careers",
  "portal_url": "https://uclahealth.avature.net/careers/SearchJobs",
  "query": null,
  "source": "avature.net",
  "source_url": "https://uclahealth.avature.net/careers/SearchJobs?jobOffset=0&jobRecordsPerPage=12",
  "tenant": "uclahealth",
  "total_results": 697
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_results` | Total number of job postings matching the query or portal filter. |
| `count` | Number of job items returned in the current response page. |
| `next_offset` | The 0-based offset integer to supply in subsequent requests to retrieve the next page of results. |
| `items[].id` | The internal Avature posting identifier for the job. |
| `items[].title` | The official title of the job opening. |
| `items[].category` | The functional department or category assigned to the role. |
| `items[].location` | The primary geographic work location as text (typically city, state, country). |
| `items[].posted_date` | The date the job posting was published, formatted as MM/DD/YYYY. |
| `items[].reference` | The employer's requisition or reference code for the position. |
| `items[].url` | The direct web address to the full job listing on the employer's Avature portal. |

### Notes

- Supply exactly one of tenant or url to identify the target portal; portal_path defaults to 'careers' if omitted.
- Paginate through results by passing next_offset as the offset parameter in your next request.
- While per_page accepts values between 1 and 100, some employer portals enforce fixed internal page limits.
- To retrieve the complete job description and extended metadata for an individual role, query [avature/job](job.md).
- Data comes from Avature career portals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/avature/jobs.json`](../../../catalog/models/avature/jobs.json) · Store page: https://www.sandbase.ai/model/avature/jobs
