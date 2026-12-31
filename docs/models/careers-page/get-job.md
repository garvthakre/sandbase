# Manatal Careers Page Job Details API: pricing, parameters and code examples

`careers-page/get-job` · data API · Manatal Careers Page · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/manatal-careers-page.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=careers-page%2Fget-job#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading the full description, location, department, and apply link of a specific careers-page.com job posting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=careers-page%2Fget-job#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=careers-page%2Fget-job#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "careers-page/get-job", "job_hash": "QV6V5YVR", "slug": "manatal"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('careers-page/get-job', {'job_hash': 'QV6V5YVR', 'slug': 'manatal'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("careers-page/get-job", {
  "job_hash": "QV6V5YVR",
  "slug": "manatal"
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
	result, err := c.Run(ctx, "careers-page/get-job", sandbase.Params{
		"job_hash": "QV6V5YVR",
		"slug": "manatal",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/careers-page/get-job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full careers-page.com job URL.  |
| `slug` | string |  | Company career-page slug.  |
| `job_hash` | string |  | Job hash identifier from the job URL.  |

## Details

This API retrieves full details for a single job listing hosted on Manatal's careers-page.com platform. Requests accept either the company slug alongside a job hash identifier, or the direct careers-page.com posting URL. The response includes the complete description, department, location, and application link.

### Use cases

- Displaying the full job specification and requirements on external job aggregators.
- Extracting direct application URLs to redirect candidates to Manatal's hosted application form.
- Analyzing job description text and role requirements for recruitment intelligence systems.
- Verifying role availability and details discovered via job listing indexes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/careers-page/get-job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_hash": "QV6V5YVR", "slug": "manatal"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_hash` | string | No | Job hash identifier from the job URL. |
| `slug` | string | No | Company career-page slug. |
| `url` | string | No | Full careers-page.com job URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "apply_url": "https://www.careers-page.com/manatal/job/QV6V5YVR/apply",
  "company_name": "Manatal Co LTD",
  "company_slug": "manatal",
  "department": "Customer Success",
  "description": "About Manatal Manatal is an HRTech software service (B2B SaaS) company headquartered in Bangkok, Thailand. Manatal is one of the fastest-growing start-ups in...",
  "job_hash": "QV6V5YVR",
  "location": "Bangkok, Bangkok, Thailand",
  "title": "Customer Support Executive (Morning and Afternoon)",
  "url": "https://www.careers-page.com/manatal/job/QV6V5YVR"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official job title for the open position. |
| `department` | The department or business unit managing the role. |
| `location` | The primary work location, typically formatted as city, region, and country. |
| `description` | The complete text of the job description, including company overview, duties, and candidate requirements. |
| `apply_url` | The direct web address where applicants can submit their application. |
| `url` | The public web address of the job listing on careers-page.com. |
| `company_name` | The registered name of the hiring organization. |
| `company_slug` | The unique URL identifier for the company on the career page platform. |
| `job_hash` | The unique alphanumeric code identifying this specific job posting. |

### Notes

- Jobs can be queried either by providing both the `slug` and `job_hash`, or by providing the full `url` parameter.
- You can retrieve available job hashes for an organization using the [careers-page/list-jobs](list-jobs.md) endpoint.
- For high-level organization information separate from individual postings, use the [careers-page/get-company](get-company.md) endpoint.
- Data comes from Manatal Careers Page and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/careers-page/get-job.json`](../../../catalog/models/careers-page/get-job.json) · Store page: https://www.sandbase.ai/model/careers-page/get-job
