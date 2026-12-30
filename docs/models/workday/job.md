# Workday Job Posting Details API: pricing, parameters and code examples

`workday/job` · data API · Workday · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/workday.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=workday%2Fjob#inspect)

**Price:** variable (reference: $0.0004) · **Modes:** sync

Get full details for a single job opening from a Workday careers site link, including the title, company, locations, and full description text.

## Pricing

- Usage-based. Billed per call from metered usage; the reference price is typical. Reference: **$0.0004**

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=workday%2Fjob#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=workday%2Fjob#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "workday/job", "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MD-Remote/Senior-Account-Manager-Fed-Health_JR2031265"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('workday/job', {'url': 'https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MD-Remote/Senior-Account-Manager-Fed-Health_JR2031265'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("workday/job", {
  "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MD-Remote/Senior-Account-Manager-Fed-Health_JR2031265"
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
	result, err := c.Run(ctx, "workday/job", sandbase.Params{
		"url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MD-Remote/Senior-Account-Manager-Fed-Health_JR2031265",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/workday/job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | The job posting's link on a Workday careers site, as Workday Jobs returns it in url, for example…  |

## Details

This endpoint returns metadata and text content for an individual Workday job posting. It requires the full URL of the opening from an employer's Workday careers site. Returned fields include employment type, job identifiers, location lists, and posting timestamps.

### Use cases

- Extract full job descriptions from targeted career pages to evaluate role requirements.
- Track active job vacancies and office locations across specific employer portals.
- Import structured employment terms and job identifiers into internal recruitment databases.
- Monitor posting timestamps to determine how long specific positions remain open.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/workday/job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MD-Remote/Senior-Account-Manager-Fed-Health_JR2031265"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | The job posting's link on a Workday careers site, as Workday Jobs returns it in url, for example https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MD-Remote/Senior-Account-Manager-Fed-Health_JR2031265. Links with a language segment such as /en-US/ also work; links on myworkdaysite.com are not supported. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": {
    "company": "2100 NVIDIA USA",
    "country": "United States of America",
    "description": "Join our team and help shape a lasting impact on the world! NVIDIA is the engine of modern artificial intelligence—the most significant technology breakthrou...",
    "employmentType": "full_time",
    "id": "JR2031265",
    "location": "US, MD, Remote",
    "locations": [
      "US, MD, Remote"
    ],
    "postedText": "Posted 20 Days Ago",
    "postedUtc": 1796688000,
    "remote": null,
    "title": "Senior Account Manager Fed Health",
    "url": "https://nvidia.wd5.myworkdayjobs.com/NVIDIAExternalCareerSite/job/US-MD-Remote/Senior-Account-Manager-Fed-Health_JR2031265",
    "workplaceType": null
  },
  "found": true
}
```

### Response fields

| Field | Meaning |
|---|---|
| `found` | A boolean indicating whether the job posting was located. |
| `data.id` | The internal reference or requisition identifier for the job. |
| `data.title` | The official title of the job position. |
| `data.company` | The hiring company or entity associated with the role. |
| `data.description` | The full text description and requirements for the position. |
| `data.employmentType` | The classification of the role, such as full_time. |
| `data.location` | The primary location designated for the role. |
| `data.locations[]` | An allowed location where the job position can be performed. |
| `data.postedUtc` | The posting date as a Unix timestamp in seconds. |

### Notes

- The url parameter must point to a standard myworkdayjobs.com domain; myworkdaysite.com links are not supported.
- Links containing language path segments such as /en-US/ are accepted.
- The found field returns false if the job opening is invalid or no longer accessible.

### Pricing

Billed at the data source's reported cost for the call, at most $0.0004 per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/workday/job.json`](../../../catalog/models/workday/job.json) · Store page: https://www.sandbase.ai/model/workday/job
