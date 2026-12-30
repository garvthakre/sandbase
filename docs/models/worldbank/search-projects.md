# World Bank Projects, Documents & News Search Projects API: pricing, parameters and code examples

`worldbank/search-projects` · data API · World Bank Projects, Documents & News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/world-bank-projects-documents-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=worldbank%2Fsearch-projects#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding World Bank loans, grants, and infrastructure/energy/climate projects by topic, country, or status.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=worldbank%2Fsearch-projects#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=worldbank%2Fsearch-projects#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "worldbank/search-projects"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('worldbank/search-projects', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("worldbank/search-projects", {});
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
	result, err := c.Run(ctx, "worldbank/search-projects", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/worldbank/search-projects` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of projects to return (default 10).  |
| `query` | string |  | Keyword query (e.g. solar, water, railway).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `status` | string |  | Optional project status filter (e.g. Active, Closed, Pipeline).  |
| `country_code` | string |  | Optional ISO2 country code filter (e.g. MA, IN, BR).  |

## Details

This API returns a paginated list of World Bank-funded development projects along with their financial commitments, approving bodies, and current statuses. It accepts optional filter parameters including a keyword query, an ISO2 country code, and project status.

### Use cases

- Tracking active climate, infrastructure, and energy loans by sector or keyword.
- Monitoring all World Bank projects and total financial commitments within a specific country.
- Filtering for pipeline or newly approved initiatives to forecast development funding.
- Extracting project IDs to query full project details or related documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/worldbank/search-projects" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country_code` | string | No | Optional ISO2 country code filter (e.g. MA, IN, BR). |
| `limit` | number | No | Maximum number of projects to return (default 10). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Keyword query (e.g. solar, water, railway). |
| `status` | string | No | Optional project status filter (e.g. Active, Closed, Pipeline). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "approval_date": "2024-12-19T00:00:00Z",
      "borrower": "People's Republic of Bangladesh",
      "country": "Bangladesh",
      "id": "P176429",
      "implementing_agency": "Chattogram Water Supply and Sewerage Authority",
      "lending_instrument": "Investment Project Financing",
      "name": "Chattogram Water Supply Improvement Project",
      "region": "South Asia",
      "status": "Active",
      "total_commitment": "280,000,000",
      "url": "https://projects.worldbank.org/en/projects-operations/project-detail/P176429"
    }
  ],
  "source_url": "https://search.worldbank.org/api/v2/projects?format=json&rows=10&os=0",
  "total": 22729
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of project records returned in the current response. |
| `total` | The total number of projects matching the query criteria across all pages. |
| `items[].id` | The unique World Bank project identifier, such as P176429. |
| `items[].name` | The official title of the development project. |
| `items[].status` | The project lifecycle status, such as Active, Closed, or Pipeline. |
| `items[].total_commitment` | Total financial commitment amount formatted as a comma-separated string. |
| `items[].approval_date` | The project approval timestamp formatted in ISO 8601 UTC. |
| `items[].country` | The name of the recipient country. |
| `items[].implementing_agency` | The government ministry, department, or organization executing the project. |
| `items[].url` | The web URL to the public project detail page on the World Bank website. |

### Notes

- Pagination uses zero-based offset indexing via the `offset` parameter, and `limit` defaults to 10 records.
- Country filters must be supplied as two-letter ISO2 country codes, such as MA, IN, or BR.
- Individual projects can be inspected further by passing `items[].id` to [worldbank/get-project](get-project.md).
- To find project reports and publications related to these initiatives, query [worldbank/search-documents](search-documents.md).
- Data comes from World Bank Projects, Documents & News and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/worldbank/search-projects.json`](../../../catalog/models/worldbank/search-projects.json) · Store page: https://www.sandbase.ai/model/worldbank/search-projects
