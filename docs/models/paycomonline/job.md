# Paycom career pages Job API: pricing, parameters and code examples

`paycomonline/job` · data API · Paycom career pages · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/paycom-career-pages.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=paycomonline%2Fjob#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a job_id from search or job_map, or a pasted https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/jobs/{job_id} URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=paycomonline%2Fjob#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=paycomonline%2Fjob#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "paycomonline/job", "clientkey": "8CEA2D4873AD169B8A3905A681FB7CE6", "job_id": 75790}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('paycomonline/job', {'clientkey': '8CEA2D4873AD169B8A3905A681FB7CE6', 'job_id': 75790})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("paycomonline/job", {
  "clientkey": "8CEA2D4873AD169B8A3905A681FB7CE6",
  "job_id": 75790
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
	result, err := c.Run(ctx, "paycomonline/job", sandbase.Params{
		"clientkey": "8CEA2D4873AD169B8A3905A681FB7CE6",
		"job_id": 75790,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/paycomonline/job` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted posting URL https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/jobs/{job_id}. Exactly one of url or clientkey+job_id. Pattern:…  |
| `job_id` | number |  | Numeric posting id from search.jobs[].job_id, job_map or the URL path /jobs/{job_id}.  |
| `clientkey` | string |  | The employer's 32-hex Paycom job-board key, i.e. the {clientkey} in https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/career-page or ?clientkey=. Exactly one of clientkey or url. Pattern: ^[0-9A-Fa-f]{32}$.  |

## Details

This API retrieves complete details for a single job posting on a Paycom career portal. It returns full role metadata, including employer details, structured and textual compensation, location addresses, and HTML-formatted job descriptions and qualifications. Requests require either a direct posting URL or both a 32-character hexadecimal client key and a numeric job ID.

### Use cases

- Displaying the full description and qualification requirements for a specific Paycom job posting.
- Extracting structured salary ranges, hourly rates, and currency data for compensation benchmarking.
- Verifying physical workplace addresses and secondary locations for geo-targeted job boards.
- Checking whether a role is still open for applications via the apply availability status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/paycomonline/job" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"clientkey": "8CEA2D4873AD169B8A3905A681FB7CE6", "job_id": 75790}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `clientkey` | string | No | The employer's 32-hex Paycom job-board key, i.e. the {clientkey} in https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/career-page or ?clientkey=. Exactly one of clientkey or url. Pattern: ^[0-9A-Fa-f]{32}$. |
| `job_id` | number | No | Numeric posting id from search.jobs[].job_id, job_map or the URL path /jobs/{job_id}. |
| `url` | string | No | A pasted posting URL https://www.paycomonline.net/v4/ats/web.php/portal/{clientkey}/jobs/{job_id}. Exactly one of url or clientkey+job_id. Pattern: ^https?://(www\.)?paycomonline\.net/v4/ats/web\.php/portal/[0-9A-Fa-f]{32}/jobs/[0-9]+. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "country": "USA",
    "locality": "Oklahoma City",
    "postal_code": "73105",
    "region": "OK",
    "street": "409 NE 28TH STREET"
  },
  "apply_available": true,
  "base_salary": {
    "currency": "USD",
    "max": 14.15,
    "min": 14,
    "unit": "HOUR"
  },
  "city": "Oklahoma City",
  "client_code": "0F288",
  "clientkey": "8CEA2D4873AD169B8A3905A681FB7CE6",
  "company_name": "ONCUE MARKETING LLC",
  "country_paid_in": null,
  "date_posted": "2024-08-01",
  "description_html": "<p> </p>\n\n<p><strong>POSITION SUMMARY</strong><br />\nUnder the direct supervision of the OnCue Kitchen Manager, this position performs basic food service fun...",
  "description_title": "Description",
  "education_level": null,
  "employment_type": "FULL_TIME",
  "end_date": null,
  "industry": null,
  "is_hot_job": true,
  "is_quick_apply": false,
  "job_category": null,
  "job_id": 75790,
  "job_shift": "Any",
  "level": null,
  "location": "OKC Metro - Oklahoma City, OK 73105",
  "observed_at_ms": 1798442277360,
  "position_type": "Full-Time/Part-Time",
  "qualifications_html": "<p><strong>QUALIFICATIONS:</strong></p>\n\n<ul>\n\t<li>Strong interpersonal skills and conflict resolution abilities</li>\n\t<li>High level of integrity and profes...",
  "qualifications_title": "Qualifications",
  "remote_type": null,
  "salary_range": "$14.00 - $14.15 Hourly",
  "secondary_locations": [],
  "source": "paycomonline.net",
  "start_date": null,
  "title": "FOOD SERVICE ASSOCIATE - OKC METRO",
  "travel_percentage": null,
  "url": "https://www.paycomonline.net/v4/ats/web.php/portal/8CEA2D4873AD169B8A3905A681FB7CE6/jobs/75790",
  "valid_through": null,
  "work_hours": "Any",
  "youtube_video_id": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `job_id` | The unique numeric identifier for the job posting. |
| `title` | The job title as listed by the employer. |
| `company_name` | The legal or operating name of the hiring employer. |
| `address.street` | The physical street address of the job location. |
| `base_salary.min` | The minimum pay rate as a float, expressed according to base_salary.unit. |
| `base_salary.unit` | The compensation frequency, such as HOUR or YEAR. |
| `date_posted` | The date the job was published, formatted as YYYY-MM-DD. |
| `description_html` | The main job overview and responsibilities rendered as an HTML string. |
| `qualifications_html` | The list of required skills, experience, and credentials rendered as an HTML string. |
| `apply_available` | A boolean indicating whether the posting is currently accepting candidate applications. |

### Notes

- You must provide either the full posting 'url' or both 'clientkey' and 'job_id'.
- The 'clientkey' parameter must be a 32-character hexadecimal string found in Paycom portal paths.
- Identifiers for 'job_id' and 'clientkey' can be sourced using [paycomonline/search](search.md) or [paycomonline/job-map](job-map.md).
- Data comes from Paycom career pages and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/paycomonline/job.json`](../../../catalog/models/paycomonline/job.json) · Store page: https://www.sandbase.ai/model/paycomonline/job
