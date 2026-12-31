# JobLeads Job Posting Details API: pricing, parameters and code examples

`jobleads/get-job` · data API · JobLeads · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/jobleads.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=jobleads%2Fget-job#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Given a jobleads.com job URL such as https://www.jobleads.com/us/job/{title}--{city}--{id}, or a URL from search_jobs, to read the full posting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=jobleads%2Fget-job#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=jobleads%2Fget-job#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "jobleads/get-job", "url": "https://www.jobleads.com/us/job/onsite-staffing-coordinator-workforce-attendance-lead--hanover--eb87518da5e1634ee6ce1d0b1bedcaa66"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('jobleads/get-job', {'url': 'https://www.jobleads.com/us/job/onsite-staffing-coordinator-workforce-attendance-lead--hanover--eb87518da5e1634ee6ce1d0b1bedcaa66'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("jobleads/get-job", {
  "url": "https://www.jobleads.com/us/job/onsite-staffing-coordinator-workforce-attendance-lead--hanover--eb87518da5e1634ee6ce1d0b1bedcaa66"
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
	result, err := c.Run(ctx, "jobleads/get-job", sandbase.Params{
		"url": "https://www.jobleads.com/us/job/onsite-staffing-coordinator-workforce-attendance-lead--hanover--eb87518da5e1634ee6ce1d0b1bedcaa66",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/jobleads/get-job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Job page URL, e.g. https://www.jobleads.com/gb/job/warehouse-office-manager--glasgow--ec8af3d4534810139dca5813a20e70a88. Pattern: ^https?://.  |

## Details

The JobLeads Get Job API retrieves structured data and the full description for a single JobLeads job posting. It accepts a specific JobLeads posting URL, such as one obtained from search results, and returns details including job title, company, salary ranges, location breakdown, and parsed qualification tags.

### Use cases

- Fetch full job descriptions and requirement tags for URLs discovered via search.
- Extract structured salary minimums, maximums, and pay periods for compensation benchmarking.
- Populate internal job boards or applicant tracking systems with structured job metadata.
- Verify whether a specific JobLeads posting is still active or has expired.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/jobleads/get-job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.jobleads.com/us/job/onsite-staffing-coordinator-workforce-attendance-lead--hanover--eb87518da5e1634ee6ce1d0b1bedcaa66"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Job page URL, e.g. https://www.jobleads.com/gb/job/warehouse-office-manager--glasgow--ec8af3d4534810139dca5813a20e70a88. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "company": "Axiom Staffing Group",
  "contract_type": "Full time",
  "country": "US",
  "date_posted": "2026-09-01",
  "description": "Axiom Staffing is seeking an onsite Staffing Coordinator at a local distribution center in Hanover, PA. The Onsite Staffing Coordinator manages the day-to-da...",
  "education": [
    "High school diploma"
  ],
  "employment_types": [
    "FULL_TIME"
  ],
  "id": "eb87518da5e1634ee6ce1d0b1bedcaa66",
  "location": {
    "city": "Hanover",
    "country": "US",
    "postal_code": "17331",
    "region": "York County",
    "text": "Hanover (York County)"
  },
  "observed_at_ms": 1798436659342,
  "posted_label": "14 days+",
  "qualifications": [
    "High school diploma or equivalent."
  ],
  "responsibilities": [
    "Monitor daily attendance, call-offs, tardiness, and staffing levels."
  ],
  "salary": {
    "currency": "USD",
    "max": 30000,
    "min": 22000,
    "period": "year",
    "text": "USD 22,000 - 30,000"
  },
  "skills": [
    "Communication"
  ],
  "summary": "Axiom Staffing is seeking an onsite Staffing Coordinator at a local distribution center in Hanover, PA. The Onsite Staffing Coordinator manages the day-to-da...",
  "title": "Onsite Staffing Coordinator: Workforce & Attendance Lead",
  "tools": [
    "Timekeeping software"
  ],
  "url": "https://www.jobleads.com/us/job/onsite-staffing-coordinator-workforce-attendance-lead--hanover--eb87518da5e1634ee6ce1d0b1bedcaa66",
  "workplace": "On-site"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique alphanumeric identifier of the job posting extracted from the URL. |
| `title` | Job title as listed on the posting. |
| `company` | Name of the hiring company or recruitment agency. |
| `workplace` | Work arrangement classification, such as On-site, Hybrid, or Remote. |
| `location.text` | Human-readable location string, including city and region or county. |
| `salary.min` | Lower bound of the advertised salary range as a numeric value. |
| `salary.period` | Pay frequency for the stated salary, such as year or hour. |
| `date_posted` | Original publication date of the listing in YYYY-MM-DD format. |
| `qualifications[]` | List of parsed candidate qualifications and experience requirements. |
| `description` | Full text of the job description formatted as Markdown. |

### Notes

- The url parameter must be a fully qualified JobLeads URL starting with http:// or https://, commonly obtained from [jobleads/search-jobs](search-jobs.md).
- Postings that have expired or been taken down by JobLeads return a not_found error status.
- The salary object is populated only when compensation figures are explicitly stated in the job listing; otherwise, it may be omitted or null.
- Data comes from JobLeads and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/jobleads/get-job.json`](../../../catalog/models/jobleads/get-job.json) · Store page: https://www.sandbase.ai/model/jobleads/get-job
