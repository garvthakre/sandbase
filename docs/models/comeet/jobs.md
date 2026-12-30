# Comeet job boards Jobs API: pricing, parameters and code examples

`comeet/jobs` · data API · Comeet job boards · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/comeet-job-boards.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=comeet%2Fjobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To browse or search open jobs on a Comeet career board by keyword, department, location, country, remote status, or employment type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=comeet%2Fjobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=comeet%2Fjobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "comeet/jobs", "company": "xsightlabs", "company_uid": "46.00C"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('comeet/jobs', {'company': 'xsightlabs', 'company_uid': '46.00C'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("comeet/jobs", {
  "company": "xsightlabs",
  "company_uid": "46.00C"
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
	result, err := c.Run(ctx, "comeet/jobs", sandbase.Params{
		"company": "xsightlabs",
		"company_uid": "46.00C",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/comeet/jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Pasted Comeet career board URL (https://www.comeet.com/jobs/<company>/<company_uid>). Provide either url or company + company_uid. Pattern: ^https?://.  |
| `page` | number |  | 1-based page number (default 1).  |
| `query` | string |  | Case-insensitive keyword filter matched against title, department, location, and description text.  |
| `company` | string |  | Employer slug in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. xsightlabs, soliduslabs, Claroty). Pattern: ^[A-Za-z0-9._-]{1,120}$.  |
| `country` | string |  | Case-insensitive country code or substring filter (e.g. US, IL).  |
| `location` | string |  | Case-insensitive location substring filter matched against location name, city, state, or country.  |
| `per_page` | number |  | Positions per page, 1 to 100 (default 25).  |
| `department` | string |  | Case-insensitive department substring filter (e.g. R&D, Sales).  |
| `company_uid` | string |  | Employer UID in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. 46.00C, E6.007, F2.004). Pattern: ^[A-Za-z0-9._-]{3,32}$.  |
| `remote_only` | boolean |  | When true, return only positions where location.is_remote is true or workplace_type is Remote.  |
| `employment_type` | string |  | Case-insensitive employment type filter (e.g. Full-time).  |

## Details

Returns active job listings, department counts, and location facets from an employer's Comeet career board. Requests require either a full career board URL or both a company slug and company UID. Optional parameters support filtering positions by search query, location, department, country, employment type, or remote status.

### Use cases

- Aggregating open job listings from an employer's Comeet board into a central recruitment database.
- Monitoring headcount growth and department-level hiring priorities across target companies.
- Filtering a company's open positions to extract strictly remote or hybrid employment opportunities.
- Extracting direct application emails and hosted job links for automated candidate matching.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/comeet/jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"company": "xsightlabs", "company_uid": "46.00C"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `company` | string | No | Employer slug in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. xsightlabs, soliduslabs, Claroty). Pattern: ^[A-Za-z0-9._-]{1,120}$. |
| `company_uid` | string | No | Employer UID in the Comeet board URL https://www.comeet.com/jobs/<company>/<company_uid> (e.g. 46.00C, E6.007, F2.004). Pattern: ^[A-Za-z0-9._-]{3,32}$. |
| `country` | string | No | Case-insensitive country code or substring filter (e.g. US, IL). |
| `department` | string | No | Case-insensitive department substring filter (e.g. R&D, Sales). |
| `employment_type` | string | No | Case-insensitive employment type filter (e.g. Full-time). |
| `location` | string | No | Case-insensitive location substring filter matched against location name, city, state, or country. |
| `page` | number | No | 1-based page number (default 1). |
| `per_page` | number | No | Positions per page, 1 to 100 (default 25). |
| `query` | string | No | Case-insensitive keyword filter matched against title, department, location, and description text. |
| `remote_only` | boolean | No | When true, return only positions where location.is_remote is true or workplace_type is Remote. |
| `url` | string | No | Pasted Comeet career board URL (https://www.comeet.com/jobs/<company>/<company_uid>). Provide either url or company + company_uid. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_url": "https://www.comeet.com/jobs/xsightlabs/46.00C",
  "company": "xsightlabs",
  "company_name": "Xsight Labs",
  "company_uid": "46.00C",
  "departments": [
    {
      "count": 24,
      "name": "R&D"
    }
  ],
  "locations": [
    {
      "count": 17,
      "country": "IL",
      "name": "Israel, Givatayim"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798476538103,
  "page": 1,
  "per_page": 25,
  "positions": [
    {
      "department": "R&D",
      "email": "xsightlabs.6C.47D@applynow.io",
      "employment_type": "Full-time",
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
        "timezone": "America/Los_Angeles"
      },
      "name": "Customer Technical Program Manager",
      "picture_url": null,
      "time_updated": "2026-11-04T19:35:34Z",
      "uid": "6C.47D",
      "url_active_page": "https://xsightlabs.com/careers/jobs/6C.47D/customer-technical-program-manager",
      "url_comeet_hosted_page": "https://www.comeet.com/jobs/xsightlabs/46.00C/customer-technical-program-manager/6C.47D",
      "workplace_type": "Hybrid"
    }
  ],
  "source": "comeet.com",
  "source_url": "https://www.comeet.com/jobs/xsightlabs/46.00C",
  "total_matched": 32,
  "total_pages": 2,
  "total_positions": 32
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company_name` | Display name of the hiring organization. |
| `departments[].name` | Name of the functional department or business unit. |
| `departments[].count` | Total count of open positions listed under the department. |
| `positions[].uid` | Unique alphanumeric identifier for the specific job posting. |
| `positions[].name` | Job title of the open position. |
| `positions[].workplace_type` | Workplace policy category, such as On-site, Hybrid, or Remote. |
| `positions[].location.timezone` | IANA time zone string associated with the primary job location. |
| `positions[].time_updated` | ISO 8601 UTC timestamp showing when the position was last modified. |
| `total_positions` | Total number of open positions currently listed across the board. |

### Notes

- Specify the target board using either the full Comeet career URL in `url` or a combination of `company` and `company_uid`.
- Pagination is controlled via `page` (1-based index) and `per_page` (integer from 1 to 100, default is 25).
- To fetch full job descriptions and application requirements for a specific position, pass its `uid` to [comeet/job](job.md).
- Data comes from Comeet job boards and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/comeet/jobs.json`](../../../catalog/models/comeet/jobs.json) · Store page: https://www.sandbase.ai/model/comeet/jobs
