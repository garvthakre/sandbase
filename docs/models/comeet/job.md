# Comeet job boards Job API: pricing, parameters and code examples

`comeet/job` · data API · Comeet job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comeet-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comeet%2Fjob#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read the complete description, requirements, and structured metadata of one Comeet job posting by company + company_uid + position_uid or pasted position URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comeet%2Fjob#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comeet%2Fjob#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comeet/job", "company": "xsightlabs", "company_uid": "46.00C", "position_uid": "3E.57F"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comeet/job', {'company': 'xsightlabs', 'company_uid': '46.00C', 'position_uid': '3E.57F'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comeet/job", {
  "company": "xsightlabs",
  "company_uid": "46.00C",
  "position_uid": "3E.57F"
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
	result, err := c.Run(ctx, "comeet/job", sandbase.Params{
		"company": "xsightlabs",
		"company_uid": "46.00C",
		"position_uid": "3E.57F",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comeet/job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted Comeet position URL (https://www.comeet.com/jobs/<company>/<company_uid>/<slug>/<position_uid>). Provide either url or company + company_uid + position_uid. Pattern: ^https?://.  |
| `slug` | string |  | Optional URL slug for the position (defaults to 'position' when omitted). Pattern: ^[^/?#\s]{1,200}$.  |
| `company` | string |  | Employer slug in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. xsightlabs, soliduslabs, Claroty). Pattern: ^[A-Za-z0-9._-]{1,120}$.  |
| `company_uid` | string |  | Employer UID in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. 46.00C, E6.007, F2.004). Pattern: ^[A-Za-z0-9._-]{3,32}$.  |
| `position_uid` | string |  | Position UID from the Comeet job URL or jobs output (e.g. 3E.57F). Pattern: ^[A-Za-z0-9._-]{3,32}$.  |

## Details

This API retrieves full structured details for a single job posting on Comeet (Spark Hire Recruit), including parsed job descriptions, requirements, location details, and application URLs. It accepts either a direct Comeet position URL or a combination of the company slug, company UID, and position UID.

### Use cases

- Display complete job descriptions and requirements on an external jobs board.
- Verify whether a position supports remote or hybrid arrangements before recommending it to job seekers.
- Track updates to specific open roles by monitoring the updated timestamp.
- Route applicant submissions directly to the posting's dedicated application email address.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comeet/job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "xsightlabs", "company_uid": "46.00C", "position_uid": "3E.57F"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | No | Employer slug in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. xsightlabs, soliduslabs, Claroty). Pattern: ^[A-Za-z0-9._-]{1,120}$. |
| `company_uid` | string | No | Employer UID in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. 46.00C, E6.007, F2.004). Pattern: ^[A-Za-z0-9._-]{3,32}$. |
| `position_uid` | string | No | Position UID from the Comeet job URL or jobs output (e.g. 3E.57F). Pattern: ^[A-Za-z0-9._-]{3,32}$. |
| `slug` | string | No | Optional URL slug for the position (defaults to 'position' when omitted). Pattern: ^[^/?#\s]{1,200}$. |
| `url` | string | No | Pasted Comeet position URL (https://www.comeet.com/jobs/<company>/<company_uid>/<slug>/<position_uid>). Provide either url or company + company_uid + position_uid. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_url": "https://www.comeet.com/jobs/xsightlabs/46.00C",
  "company": "xsightlabs",
  "company_name": "Xsight Labs",
  "company_uid": "46.00C",
  "department": "R&D",
  "description_text": "We are looking for an experienced Software Security Architect to join Xsight Labs' Software\norganization and lead the security architecture for our current a...",
  "email": "xsightlabs.3E.57F@applynow.io",
  "employment_type": null,
  "experience_level": null,
  "is_internal": false,
  "is_remote": true,
  "location": {
    "city": "Saratoga",
    "country": "US",
    "is_remote": true,
    "location_uid": "39.607",
    "name": "USA, Silicon Valley",
    "postal_code": "95070",
    "state": "CA",
    "street_name": "12930 Saratoga Avenue",
    "street_number": "12930",
    "timezone": "America/Los_Angeles"
  },
  "name": "Software Security Architect",
  "observed_at_ms": 1798476540657,
  "picture_url": null,
  "position_slug": "software-security-architect",
  "requirements_text": "Required Skills and Experience\n B.Sc. or M.Sc. in Computer Science, Computer Engineering, Electrical Engineering, or equivalent practical experience.\n 10+ ...",
  "sections": [
    {
      "html": "<p class=\"editor-paragraph\"><span style=\"white-space: pre-wrap;\">We are looking for an experienced Software Security Architect to join Xsight Labs' Software<...",
      "name": "Description",
      "order": 1,
      "text": "We are looking for an experienced Software Security Architect to join Xsight Labs' Software\norganization and lead the security architecture for our current a..."
    }
  ],
  "source": "comeet.com",
  "source_url": "https://www.comeet.com/jobs/xsightlabs/46.00C/position/3E.57F",
  "time_updated": "2026-12-08T13:30:51Z",
  "uid": "3E.57F",
  "url_active_page": "https://xsightlabs.com/careers/jobs/3E.57F/software-security-architect",
  "url_comeet_hosted_page": "https://www.comeet.com/jobs/xsightlabs/46.00C/software-security-architect/3E.57F",
  "workplace_type": "Hybrid"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Official title of the job position. |
| `department` | Department or business unit within the company offering the role. |
| `workplace_type` | Workplace arrangement classification, such as Hybrid or Remote. |
| `location.city` | City where the role or assigned office is located. |
| `location.is_remote` | Boolean flag indicating whether the position is remote-eligible. |
| `description_text` | Plain-text description of the job role and responsibilities. |
| `requirements_text` | Plain-text list of qualifications, skills, and experience required. |
| `sections[].html` | Raw HTML snippet for an individual content section of the job posting. |
| `time_updated` | ISO 8601 UTC timestamp indicating when the job posting was last modified. |
| `email` | Dedicated email address generated for receiving candidate applications for this role. |

### Notes

- You must provide either the full position `url` or all three parameters: `company`, `company_uid`, and `position_uid`.
- Position UIDs for a company can be discovered using the [comeet/jobs](jobs.md) API.
- The posting body is delivered both as consolidated plain-text fields (`description_text`, `requirements_text`) and as an ordered list of rich HTML fragments under `sections[]`.
- Data comes from Comeet job boards and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comeet/job.json`](../../../catalog/models/comeet/job.json) · Store page: https://www.sandbase.ai/model/comeet/job
