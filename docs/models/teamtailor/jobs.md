# Teamtailor career sites Jobs API: pricing, parameters and code examples

`teamtailor/jobs` · data API · Teamtailor career sites · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/teamtailor-career-sites.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=teamtailor%2Fjobs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here with a tenant to enumerate or filter an employer's openings with id, title, URL, publication date, department, role, remote status, structured locations and any published salary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=teamtailor%2Fjobs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=teamtailor%2Fjobs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "teamtailor/jobs", "tenant": "cameramatics-1639649453"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('teamtailor/jobs', {'tenant': 'cameramatics-1639649453'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("teamtailor/jobs", {
  "tenant": "cameramatics-1639649453"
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
	result, err := c.Run(ctx, "teamtailor/jobs", sandbase.Params{
		"tenant": "cameramatics-1639649453",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/teamtailor/jobs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted career-site URL on <tenant>.teamtailor.com (any page). Exactly one of tenant or url. Pattern: ^https?://.  |
| `page` | number |  | 1-based page of the JSON feed; pass next_page back here. Every tenant observed served all its openings on page 1 (up to 24) and an empty page 2.  |
| `role` | string |  | Role filter, the exact name as facets lists it.  |
| `query` | string |  | Keyword search applied by Teamtailor (the career site's search box). Whitespace-only is rejected.  |
| `tenant` | string |  | The employer's Teamtailor tenant: the subdomain of https://<tenant>.teamtailor.com (e.g. cameramatics-1639649453, career, oatly). Case-insensitive. Career sites served on an employer's own domain are not accepted; use…  |
| `country` | string |  | Country filter, the exact name as facets lists it (e.g. Ireland).  |
| `location` | string |  | Location filter, the exact name as facets lists it (e.g. Dublin, IRL).  |
| `department` | string |  | Department filter, the exact name as facets lists it (e.g. Development).  |
| `include_description` | boolean |  | Include description_html and description_text per item (large). Default false keeps the result small.  |

## Details

Returns job openings listed on an employer's Teamtailor career site, enriched with structured locations, department, role, and remote status. It requires identifying the employer by either its Teamtailor tenant subdomain or a career site URL. Requests can optionally be filtered by department, country, location, role, or text search.

### Use cases

- List all open job postings for a company using its Teamtailor subdomain.
- Filter an employer's active vacancies by specific departments or countries.
- Extract direct application URLs and remote work classifications across active listings.
- Collect job IDs to subsequently retrieve detailed descriptions or application requirements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/teamtailor/jobs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tenant": "cameramatics-1639649453"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Country filter, the exact name as facets lists it (e.g. Ireland). |
| `department` | string | No | Department filter, the exact name as facets lists it (e.g. Development). |
| `include_description` | boolean | No | Include description_html and description_text per item (large). Default false keeps the result small. |
| `location` | string | No | Location filter, the exact name as facets lists it (e.g. Dublin, IRL). |
| `page` | number | No | 1-based page of the JSON feed; pass next_page back here. Every tenant observed served all its openings on page 1 (up to 24) and an empty page 2. |
| `query` | string | No | Keyword search applied by Teamtailor (the career site's search box). Whitespace-only is rejected. |
| `role` | string | No | Role filter, the exact name as facets lists it. |
| `tenant` | string | No | The employer's Teamtailor tenant: the subdomain of https://<tenant>.teamtailor.com (e.g. cameramatics-1639649453, career, oatly). Case-insensitive. Career sites served on an employer's own domain are not accepted; use the tenant subdomain. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `url` | string | No | A pasted career-site URL on <tenant>.teamtailor.com (any page). Exactly one of tenant or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "company": "CameraMatics",
  "count": 15,
  "filters": {
    "country": null,
    "department": null,
    "location": null,
    "query": null,
    "role": null
  },
  "items": [
    {
      "apply_url": "https://cameramatics-1639649453.teamtailor.com/jobs/8898133-scheduling-administrator-on-site/applications/new",
      "date_published": "2026-12-16T15:13:34+00:00",
      "department": "Customer Support",
      "id": 8898133,
      "locations": [
        {
          "city": "Carriganore",
          "country": "Ireland",
          "country_code": "IE",
          "name": "Waterford, IRL",
          "postal_code": null,
          "region": "Ireland",
          "street_address": "ArcLabs Research & Innovation Centre"
        }
      ],
      "remote_status": "onsite",
      "role": null,
      "salary": null,
      "title": "Scheduling Administrator (On-Site)",
      "url": "https://cameramatics-1639649453.teamtailor.com/jobs/8898133-scheduling-administrator-on-site",
      "uuid": "ad2a0d75-ce31-4aba-b2c0-7d2618c18334",
      "valid_through": null
    }
  ],
  "next_page": null,
  "observed_at_ms": 1798442071351,
  "page": 1,
  "source": "teamtailor.com",
  "source_url": "https://cameramatics-1639649453.teamtailor.com/jobs.json",
  "tenant": "cameramatics-1639649453",
  "tenant_url": "https://cameramatics-1639649453.teamtailor.com",
  "total": 15
}
```

### Response fields

| Field | Meaning |
|---|---|
| `company` | The display name of the employer hosting the career site. |
| `count` | The number of job openings returned in the current page. |
| `total` | The total number of openings matching the request across all pages. |
| `items[].id` | The numeric unique identifier for the job posting. |
| `items[].title` | The job title as published on the career site. |
| `items[].date_published` | The ISO 8601 timestamp with timezone offset indicating when the posting was published. |
| `items[].remote_status` | The remote work arrangement assigned to the job, such as onsite, hybrid, or none. |
| `items[].locations[].country_code` | The two-letter ISO country code for the job location. |
| `items[].apply_url` | The direct HTTPS URL to the job's application submission form. |
| `next_page` | The 1-based page index to pass for the next set of results, or null if no further pages exist. |

### Notes

- Exactly one of tenant (the subdomain of teamtailor.com) or url must be provided; custom domain URLs are not accepted.
- Filter parameters such as department, country, location, and role require exact name matches, which can be retrieved via [teamtailor/facets](facets.md).
- Pagination is 1-based using page, and further pages should only be requested when next_page is not null.
- Full HTML and plain text descriptions are omitted by default to minimize payload size; use [teamtailor/job](job.md) or set include_description to true to fetch them.
- Data comes from Teamtailor career sites and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/teamtailor/jobs.json`](../../../catalog/models/teamtailor/jobs.json) · Store page: https://www.sandbase.ai/model/teamtailor/jobs
