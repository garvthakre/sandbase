# Avature career portals Job API: pricing, parameters and code examples

`avature/job` · data API · Avature career portals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/avature-career-portals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=avature%2Fjob#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use this after jobs (or with a pasted Avature job URL) to read the complete job description, qualifications, structured metadata fields and apply link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=avature%2Fjob#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=avature%2Fjob#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "avature/job", "job_id": "32654", "tenant": "uclahealth"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('avature/job', {'job_id': '32654', 'tenant': 'uclahealth'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("avature/job", {
  "job_id": "32654",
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
	result, err := c.Run(ctx, "avature/job", sandbase.Params{
		"job_id": "32654",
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

Same call via the path form: `POST /v1/api/avature/job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted Avature job detail URL such as https://uclahealth.avature.net/careers/JobDetail/32654 or https://maximus.avature.net/careers/Job-Description/.../45607. Pattern: ^https?://.  |
| `slug` | string |  | Optional URL slug segment before job_id. Pattern: ^[A-Za-z0-9._-]{1,200}$.  |
| `job_id` | string |  | Numeric Avature job identifier (e.g. 32654, 46591). Pattern: ^[0-9]{1,15}$.  |
| `tenant` | string |  | The employer's Avature subdomain label (e.g. uclahealth, bloomberg, maximus). Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`.  |
| `portal_path` | string |  | Portal URL path segment (defaults to careers). Omit when passing url. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$.  |

## Details

This endpoint retrieves full details for a single job posting hosted on an Avature career portal. It returns the job title, full description text, direct application link, and custom portal metadata. Requests require either an Avature job detail URL or a combination of the tenant name and job ID.

### Use cases

- Fetch the complete description and requirements for a posting discovered via the [avature/jobs](jobs.md) endpoint.
- Extract the direct application URL and job reference ID from a pasted Avature posting link.
- Ingest structured job attributes such as work schedules and location tags into an internal database.
- Track updates to specific job listings and their posting status over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/avature/job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_id": "32654", "tenant": "uclahealth"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_id` | string | No | Numeric Avature job identifier (e.g. 32654, 46591). Pattern: ^[0-9]{1,15}$. |
| `portal_path` | string | No | Portal URL path segment (defaults to careers). Omit when passing url. Pattern: ^[A-Za-z0-9][A-Za-z0-9_-]{0,63}$. |
| `slug` | string | No | Optional URL slug segment before job_id. Pattern: ^[A-Za-z0-9._-]{1,200}$. |
| `tenant` | string | No | The employer's Avature subdomain label (e.g. uclahealth, bloomberg, maximus). Pattern: `^[A-Za-z0-9](?:[A-Za-z0-9-]{0,61}[A-Za-z0-9])?$`. |
| `url` | string | No | A pasted Avature job detail URL such as https://uclahealth.avature.net/careers/JobDetail/32654 or https://maximus.avature.net/careers/Job-Description/.../45607. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "apply_url": "https://uclahealth.avature.net/careers/ApplicationMethods?jobId=32654",
  "department": null,
  "description_text": "Primary Duties and Responsibilities At UCLA Health, our people are here for more than a career. They’re committed to elevating the lives of everyone they com...",
  "employment_type": "4 - Staff: Limited",
  "id": "32654",
  "location": "Los Angeles, CA, USA",
  "metadata": [
    {
      "label": "Work Location",
      "value": "Los Angeles, CA, USA"
    }
  ],
  "observed_at_ms": 1798476589747,
  "portal_name": "External Careers",
  "portal_path": "careers",
  "posted_date": "08/25/2026",
  "reference": "32568",
  "source": "avature.net",
  "source_url": "https://uclahealth.avature.net/careers/JobDetail/32654",
  "tenant": "uclahealth",
  "title": "On-Call Chaplain",
  "url": "https://uclahealth.avature.net/careers/JobDetail/32654"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The numeric identifier for the job posting as a string. |
| `title` | The job position title. |
| `description_text` | The full plain-text description of the job, including duties and qualifications. |
| `apply_url` | The direct web address where applicants can submit their application for the job. |
| `employment_type` | The employment classification or category, such as staff or limited duration. |
| `location` | The primary geographic location of the role as a formatted string. |
| `metadata[].label` | The display name for a portal-specific custom attribute, such as Work Schedule. |
| `metadata[].value` | The corresponding value for the portal-specific custom attribute. |
| `posted_date` | The date the job was published, formatted as MM/DD/YYYY. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the job data was fetched. |

### Notes

- Supply either a full Avature URL in `url`, or provide both `tenant` and `job_id` (`portal_path` defaults to 'careers' if omitted).
- When `url` is passed, omit `portal_path`, `slug`, and `tenant` parameters.
- Use [avature/jobs](jobs.md) to search or list open IDs across an employer's portal before fetching details.
- Data comes from Avature career portals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/avature/job.json`](../../../catalog/models/avature/job.json) · Store page: https://www.sandbase.ai/model/avature/job
