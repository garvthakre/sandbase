# Pinpoint careers sites Postings API: pricing, parameters and code examples

`pinpointhq/postings` · data API · Pinpoint careers sites · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pinpoint-careers-sites.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pinpointhq%2Fpostings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get active job postings, departments, and locations from an employer's Pinpoint careers site using a site URL or slug, with optional keyword filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pinpointhq%2Fpostings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pinpointhq%2Fpostings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pinpointhq/postings", "employer": "hirasmus"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pinpointhq/postings', {'employer': 'hirasmus'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pinpointhq/postings", {
  "employer": "hirasmus"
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
	result, err := c.Run(ctx, "pinpointhq/postings", sandbase.Params{
		"employer": "hirasmus",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pinpointhq/postings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted careers-site URL on <employer>.pinpointhq.com (board home, /<locale>/jobs, /postings.json ...). Exactly one of employer or url. Pattern: ^https?://.  |
| `page` | number |  | 1-based page over the (filtered) list; pass next_page back here.  |
| `keyword` | string |  | Case-insensitive substring matched by this program against title, department, division and location names (the site has no server-side text search). Whitespace-only is rejected.  |
| `employer` | string |  | The employer's Pinpoint subdomain slug: <employer> in https://<employer>.pinpointhq.com (e.g. hirasmus). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$.  |
| `per_page` | number |  | Items per page.  |
| `division_id` | string |  | Upstream division filter (division_id[]=); ids come from the divisions list. Pattern: ^[0-9]{1,20}$.  |
| `location_id` | string |  | Upstream location filter (location_id[]=); ids come from the locations list of an unfiltered call. An unknown id yields an empty board upstream. Pattern: ^[0-9]{1,20}$.  |
| `department_id` | string |  | Upstream department filter (department_id[]=); ids come from the departments list. Pattern: ^[0-9]{1,20}$.  |

## Details

This API returns active job postings, departments, divisions, and locations from an employer's Pinpoint careers site. It requires either an employer subdomain slug or a Pinpoint careers site URL. Requests can optionally be filtered by keyword or by specific department, division, and location identifiers.

### Use cases

- Enumerate all open positions for an employer to track hiring activity over time.
- Collect posting UUIDs and job IDs to fetch detailed job specifications or application forms.
- Filter job vacancies by department, division, or location identifiers to aggregate specialized roles.
- Search an employer's active openings by matching keywords across titles, departments, and locations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pinpointhq/postings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"employer": "hirasmus"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `department_id` | string | No | Upstream department filter (department_id[]=); ids come from the departments list. Pattern: ^[0-9]{1,20}$. |
| `division_id` | string | No | Upstream division filter (division_id[]=); ids come from the divisions list. Pattern: ^[0-9]{1,20}$. |
| `employer` | string | No | The employer's Pinpoint subdomain slug: <employer> in https://<employer>.pinpointhq.com (e.g. hirasmus). Case-insensitive. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `keyword` | string | No | Case-insensitive substring matched by this program against title, department, division and location names (the site has no server-side text search). Whitespace-only is rejected. |
| `location_id` | string | No | Upstream location filter (location_id[]=); ids come from the locations list of an unfiltered call. An unknown id yields an empty board upstream. Pattern: ^[0-9]{1,20}$. |
| `page` | number | No | 1-based page over the (filtered) list; pass next_page back here. |
| `per_page` | number | No | Items per page. |
| `url` | string | No | A pasted careers-site URL on <employer>.pinpointhq.com (board home, /<locale>/jobs, /postings.json ...). Exactly one of employer or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board_url": "https://hirasmus.pinpointhq.com/",
  "count": 5,
  "departments": [
    {
      "id": "52103",
      "name": "Product"
    }
  ],
  "divisions": [],
  "employer": "hirasmus",
  "filters": {
    "department_id": null,
    "division_id": null,
    "location_id": null
  },
  "items": [
    {
      "apply_url": "https://hirasmus.pinpointhq.com/en/postings/3f0665bf-bf6e-46ff-95af-cfab994e26d8/applications/new",
      "compensation": {
        "currency": "USD",
        "frequency": "year",
        "maximum": 150000,
        "minimum": 135000,
        "text": "$135,000 - $150,000 / year",
        "visible": true
      },
      "deadline_at": null,
      "department": {
        "id": "52103",
        "name": "Product"
      },
      "division": null,
      "employment_type": "full_time",
      "employment_type_text": "Full Time",
      "job_id": "627117",
      "location": {
        "city": "Nashville",
        "id": "46898",
        "name": "United States - Remote",
        "postal_code": null,
        "province": "Tennessee",
        "street_address": null
      },
      "posting_id": "629989",
      "posting_uuid": "3f0665bf-bf6e-46ff-95af-cfab994e26d8",
      "reporting_to": "Rob Fox, Chief Product Officer",
      "requisition_id": null,
      "title": "Senior Product Manager, Integrations",
      "url": "https://hirasmus.pinpointhq.com/en/postings/3f0665bf-bf6e-46ff-95af-cfab994e26d8",
      "workplace_type": "remote",
      "workplace_type_text": "Fully remote"
    }
  ],
  "keyword": null,
  "locations": [
    {
      "id": "46898",
      "name": "United States - Remote"
    }
  ],
  "matched": 5,
  "next_page": null,
  "observed_at_ms": 1798442088061,
  "page": 1,
  "per_page": 50,
  "source": "pinpointhq.com",
  "source_url": "https://hirasmus.pinpointhq.com/postings.json",
  "total": 5,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board_url` | The base URL for the employer's Pinpoint careers site. |
| `departments[].id` | Numeric string identifier for the department, usable in the department_id filter. |
| `items[].posting_uuid` | Unique UUID assigned to the specific job posting. |
| `items[].job_id` | Numeric string identifier for the underlying job requisition. |
| `items[].compensation.text` | Formatted compensation range string indicating currency, amount, and payment frequency. |
| `items[].workplace_type` | Workplace arrangement category, such as remote, hybrid, or on-site. |
| `items[].location.name` | Display name of the posting's location or remote work jurisdiction. |
| `items[].apply_url` | Direct URL to the web application form for the posting. |
| `total` | Total number of job postings matching the query criteria across all pages. |

### Notes

- Requests require exactly one identifier: either employer (the subdomain slug, such as hirasmus) or url (a full careers site URL).
- Filter IDs for department_id, division_id, and location_id can be extracted from the departments, divisions, and locations arrays returned in an unfiltered call.
- Pagination is handled via page and per_page; provide the value from next_page to retrieve subsequent results.
- Use items[].posting_uuid to retrieve full job descriptions via pinpointhq/posting or application forms via [pinpointhq/application-questions](application-questions.md).
- Data comes from Pinpoint careers sites and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pinpointhq/postings.json`](../../../catalog/models/pinpointhq/postings.json) · Store page: https://www.sandbase.ai/model/pinpointhq/postings
