# World Bank Projects, Documents & News Get Project API: pricing, parameters and code examples

`worldbank/get-project` · data API · World Bank Projects, Documents & News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/world-bank-projects-documents-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=worldbank%2Fget-project#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up full commitment, borrower, implementing agency, approval date, and status for a known World Bank project ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=worldbank%2Fget-project#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=worldbank%2Fget-project#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "worldbank/get-project", "project_id": "P122028"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('worldbank/get-project', {'project_id': 'P122028'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("worldbank/get-project", {
  "project_id": "P122028"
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
	result, err := c.Run(ctx, "worldbank/get-project", sandbase.Params{
		"project_id": "P122028",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/worldbank/get-project` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `project_id` | string | yes | World Bank project identifier (e.g. P122028).  |

## Details

This API retrieves detailed metadata for a single World Bank development project using its unique project identifier. It requires a project_id parameter such as 'P122028'. The response returns operational data including funding commitment, project status, approval dates, borrower details, and public portal links.

### Use cases

- Checking the current operational status and approval timeline of a known development project.
- Looking up the designated borrower and implementing agency for institutional compliance checks.
- Auditing the total committed funding and lending instrument associated with a specific project ID.
- Retrieving direct World Bank web URLs to display in internal reporting dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/worldbank/get-project" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"project_id": "P122028"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `project_id` | string | Yes | World Bank project identifier (e.g. P122028). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "approval_date": "2011-11-17T00:00:00Z",
  "borrower": "MASEN",
  "country": "Morocco",
  "id": "P122028",
  "implementing_agency": "MASEN",
  "lending_instrument": "Investment Project Financing",
  "name": "MA-Ouarzazate Concentrated Solar Power",
  "region": "Middle East and North Africa",
  "source_url": "https://search.worldbank.org/api/v2/projects?format=json&id=P122028",
  "status": "Closed",
  "total_commitment": "200,000,000",
  "url": "https://projects.worldbank.org/en/projects-operations/project-detail/P122028"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique World Bank project identifier, typically formatted with a leading 'P' followed by digits. |
| `name` | The official title of the project. |
| `status` | The current lifecycle phase of the project, such as 'Active' or 'Closed'. |
| `country` | The primary country where the project is implemented. |
| `region` | The World Bank regional grouping for the project location. |
| `approval_date` | The official project approval date formatted as an ISO 8601 UTC timestamp. |
| `total_commitment` | The total financial commitment amount represented as a comma-separated numeric string. |
| `borrower` | The government body or organization receiving the financing. |
| `implementing_agency` | The agency responsible for executing and managing project operations. |
| `url` | The direct URL to the project profile on the official World Bank website. |

### Notes

- The project_id parameter expects a standard World Bank identifier, commonly starting with the letter 'P' (for example, 'P122028').
- The total_commitment field returns values as comma-separated numeric strings rather than raw integers.
- If you do not have a project ID, query [worldbank/search-projects](search-projects.md) to find relevant project IDs by keyword, country, or sector.
- Data comes from World Bank Projects, Documents & News and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/worldbank/get-project.json`](../../../catalog/models/worldbank/get-project.json) · Store page: https://www.sandbase.ai/model/worldbank/get-project
