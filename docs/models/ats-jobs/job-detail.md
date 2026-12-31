# ATS Job Boards Posting Details API: pricing, parameters and code examples

`ats-jobs/job-detail` · data API · ATS Job Boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ats-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ats-jobs%2Fjob-detail#inspect)

**Price:** $0.001 per run in this example (actual price may vary) · **Modes:** sync

Retrieve full details for a single job listing across Greenhouse, Lever, Ashby, or Workable using a job link or identifier.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.001 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ats-jobs%2Fjob-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ats-jobs%2Fjob-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ats-jobs/job-detail", "job_id": "https://jobs.lever.co/palantir/6ed76ce8-4156-4b60-b120-403538bd66cd"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ats-jobs/job-detail', {'job_id': 'https://jobs.lever.co/palantir/6ed76ce8-4156-4b60-b120-403538bd66cd'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ats-jobs/job-detail", {
  "job_id": "https://jobs.lever.co/palantir/6ed76ce8-4156-4b60-b120-403538bd66cd"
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
	result, err := c.Run(ctx, "ats-jobs/job-detail", sandbase.Params{
		"job_id": "https://jobs.lever.co/palantir/6ed76ce8-4156-4b60-b120-403538bd66cd",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ats-jobs/job-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ats` | string |  | Hiring system: greenhouse, lever, ashby or workable. Not needed when company is a link or already names the system. The default is greenhouse, or ashby in compensation and departments, which do not take greenhouse;…  |
| `job_id` | string | yes | A job link such as https://jobs.lever.co/company/id, or the job_id from a list. With an ID, also pass company, and ats if the board is not on Greenhouse. A Workable job link without the company in it also needs company.  |
| `company` | string |  | The employer's board name such as stripe, a system and name such as ashby:linear, or a board link such as https://jobs.ashbyhq.com/linear. Not sure which system? Call detect_ats first.  |

## Details

This endpoint returns complete information for a specific job listing, including its full text description, locations, team, employment terms, and application link. It accepts a direct job posting URL or an individual job identifier paired with the company name and ATS platform. Supported systems include Greenhouse, Lever, Ashby, and Workable.

### Use cases

- Ingest complete job descriptions into external hiring directories.
- Extract structured workplace types and geographic requirements for talent market analysis.
- Collect direct application links to direct candidates to official employer postings.
- Track hiring requirements and qualifications listed across company departments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ats-jobs/job-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"job_id": "https://jobs.lever.co/palantir/6ed76ce8-4156-4b60-b120-403538bd66cd"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `job_id` | string | Yes | A job link such as https://jobs.lever.co/company/id, or the job_id from a list. With an ID, also pass company, and ats if the board is not on Greenhouse. A Workable job link without the company in it also needs company. |
| `ats` | string | No | Hiring system: greenhouse, lever, ashby or workable. Not needed when company is a link or already names the system. The default is greenhouse, or ashby in compensation and departments, which do not take greenhouse; compensation does not take workable either. |
| `company` | string | No | The employer's board name such as stripe, a system and name such as ashby:linear, or a board link such as https://jobs.ashbyhq.com/linear. Not sure which system? Call detect_ats first. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "job_detail",
  "platform": "ats_jobs",
  "results": {
    "apply_url": "https://jobs.lever.co/palantir/6ed76ce8-4156-4b60-b120-403538bd66cd/apply",
    "ats": "lever",
    "collected_at": "2026-12-27T18:12:26+00:00",
    "company": "palantir",
    "company_name": "Palantir",
    "description": "A World-Changing Company\n \nPalantir builds the world’s leading software for data-driven decisions and operations. By bringing the right data to the people wh...",
    "employment_type": "Full-time",
    "is_remote": false,
    "job_id": "6ed76ce8-4156-4b60-b120-403538bd66cd",
    "location": "Singapore, Singapore",
    "locations": [
      "Singapore, Singapore"
    ],
    "platform": "ats_jobs",
    "published_at": "2026-08-11T17:38:11+00:00",
    "sections": [
      {
        "content": "Provide administrative support to a portfolio of individuals/teams across the business. \n\nHandle sophisticated calendars in a fast-paced environment, and pri...",
        "heading": "Administrative Business Partner (Foundry)"
      }
    ],
    "team": "Administrative",
    "title": "Administrative Business Partner",
    "updated_at": "2026-08-11T17:38:11+00:00",
    "url": "https://jobs.lever.co/palantir/6ed76ce8-4156-4b60-b120-403538bd66cd",
    "workplace_type": "hybrid"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results.title` | Title of the open position. |
| `results.description` | Full plain text description of the position provided by the employer. |
| `results.apply_url` | Direct link where candidates submit their application. |
| `results.employment_type` | Work classification such as full-time or contract. |
| `results.locations[]` | List of geographic locations associated with the posting. |
| `results.sections[]` | List of structured content blocks containing subheadings and text requirements. |
| `results.sections[].heading` | Title of the specific section in the job listing. |
| `results.workplace_type` | Work environment classification such as remote, on-site, or hybrid. |

### Notes

- Pass a full job link to job_id, or provide a raw identifier together with company and ats.
- The ats parameter defaults to greenhouse when not explicitly stated in the request or input link.
- Workable URLs that omit the company name require setting the company parameter separately.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ats-jobs/job-detail.json`](../../../catalog/models/ats-jobs/job-detail.json) · Store page: https://www.sandbase.ai/model/ats-jobs/job-detail
