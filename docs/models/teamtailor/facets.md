# Teamtailor career sites Facets API: pricing, parameters and code examples

`teamtailor/facets` · data API · Teamtailor career sites · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/teamtailor-career-sites.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=teamtailor%2Ffacets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To discover the exact department, role, country and location values jobs accepts, and the number of openings, before or instead of listing them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=teamtailor%2Ffacets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=teamtailor%2Ffacets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "teamtailor/facets", "tenant": "cameramatics-1639649453"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('teamtailor/facets', {'tenant': 'cameramatics-1639649453'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("teamtailor/facets", {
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
	result, err := c.Run(ctx, "teamtailor/facets", sandbase.Params{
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

Same call via the path form: `POST /v1/api/teamtailor/facets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted career-site URL on <tenant>.teamtailor.com (any page). Exactly one of tenant or url. Pattern: ^https?://.  |
| `role` | string |  | Role filter, the exact name as facets lists it.  |
| `query` | string |  | Keyword search applied by Teamtailor (the career site's search box). Whitespace-only is rejected.  |
| `tenant` | string |  | The employer's Teamtailor tenant: the subdomain of https://<tenant>.teamtailor.com (e.g. cameramatics-1639649453, career, oatly). Case-insensitive. Career sites served on an employer's own domain are not accepted; use…  |
| `country` | string |  | Country filter, the exact name as facets lists it (e.g. Ireland).  |
| `location` | string |  | Location filter, the exact name as facets lists it (e.g. Dublin, IRL).  |
| `department` | string |  | Department filter, the exact name as facets lists it (e.g. Development).  |

## Details

This API returns the number of active job openings grouped by country, department, location, and role for a Teamtailor career site, along with the total count. Requests require either a Teamtailor tenant subdomain or a career site URL, and optionally accept filters to narrow down the counts.

### Use cases

- Discover valid department, role, country, and location values before fetching listings from the jobs endpoint.
- Render search filter sidebars with live opening counts matching the native Teamtailor site interface.
- Track aggregate hiring volumes across departments or regions without downloading individual job descriptions.
- Verify whether a specific department or location has active vacancies at a target employer.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/teamtailor/facets" \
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
| `location` | string | No | Location filter, the exact name as facets lists it (e.g. Dublin, IRL). |
| `query` | string | No | Keyword search applied by Teamtailor (the career site's search box). Whitespace-only is rejected. |
| `role` | string | No | Role filter, the exact name as facets lists it. |
| `tenant` | string | No | The employer's Teamtailor tenant: the subdomain of https://<tenant>.teamtailor.com (e.g. cameramatics-1639649453, career, oatly). Case-insensitive. Career sites served on an employer's own domain are not accepted; use the tenant subdomain. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]{0,62}$. |
| `url` | string | No | A pasted career-site URL on <tenant>.teamtailor.com (any page). Exactly one of tenant or url. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": [
    {
      "count": 6,
      "value": "United Kingdom"
    }
  ],
  "department": [
    {
      "count": 3,
      "value": "Customer Success"
    }
  ],
  "filters": {
    "country": null,
    "department": null,
    "location": null,
    "query": null,
    "role": null
  },
  "location": [
    {
      "count": 5,
      "value": "Austin, Texas"
    }
  ],
  "observed_at_ms": 1798442064450,
  "role": [
    {
      "count": 1,
      "value": "Cloud Data Engineer"
    }
  ],
  "source": "teamtailor.com",
  "source_url": "https://cameramatics-1639649453.teamtailor.com/jobs/faceted_search_data",
  "tenant": "cameramatics-1639649453",
  "tenant_url": "https://cameramatics-1639649453.teamtailor.com",
  "total": 15
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of active job openings matching the requested query and filters. |
| `country[].value` | Country name as configured in the career site. |
| `country[].count` | Number of job openings in the country under the currently applied filters. |
| `department[].value` | Department name as configured in the career site. |
| `department[].count` | Number of job openings in the department under the currently applied filters. |
| `location[].value` | City, region, or office location name. |
| `location[].count` | Number of job openings in the location under the currently applied filters. |
| `role[].value` | Role category title configured on the career site. |
| `observed_at_ms` | Unix timestamp in milliseconds when the facet counts were retrieved. |

### Notes

- Provide exactly one identifier: either `tenant` (the subdomain of `<tenant>.teamtailor.com`) or `url`; custom employer domains are not accepted.
- Facet categories not configured by the tenant (such as `role`) return `null` instead of an array.
- Each facet category is calculated with every other filter applied except its own, matching the native filter behavior on the career site.
- Values retrieved from facet lists can be passed directly into the query parameters of [teamtailor/jobs](jobs.md).
- Data comes from Teamtailor career sites and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/teamtailor/facets.json`](../../../catalog/models/teamtailor/facets.json) · Store page: https://www.sandbase.ai/model/teamtailor/facets
