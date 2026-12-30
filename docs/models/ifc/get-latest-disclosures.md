# International Finance Corporation Disclosures Get Latest Disclosures API: pricing, parameters and code examples

`ifc/get-latest-disclosures` · data API · International Finance Corporation Disclosures · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/international-finance-corporation-disclosures.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ifc%2Fget-latest-disclosures#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring newly disclosed World Bank IFC investment and advisory projects.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ifc%2Fget-latest-disclosures#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ifc%2Fget-latest-disclosures#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ifc/get-latest-disclosures"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ifc/get-latest-disclosures', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ifc/get-latest-disclosures", {});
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
	result, err := c.Run(ctx, "ifc/get-latest-disclosures", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ifc/get-latest-disclosures` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category` | string |  | Which disclosure category to return (default 'all').  |

## Details

This endpoint returns the latest disclosed International Finance Corporation (IFC) investment and advisory projects from the IFC landing feed. It accepts an optional category string in the request body, defaulting to all disclosure types. The response includes core project metadata such as project names, recipient companies, countries, approval statuses, and environmental risk tiers.

### Use cases

- Tracking newly published IFC development investments and advisory projects as they are disclosed.
- Monitoring environmental and social risk classifications assigned to newly initiated private sector financing.
- Triggering alerts when new projects enter approval or disbursement pipelines for specific countries.
- Collecting newly generated project numbers to query detailed disclosure records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ifc/get-latest-disclosures" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Which disclosure category to return (default 'all'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "all",
  "item_count": 10,
  "items": [
    {
      "category": "investment",
      "company_name": "LABORATORIO CLINICO AMADITA P DE GONZALEZ S A S",
      "country": "Dominican Republic",
      "disclosed_date": "2026-12-23T00:00:00",
      "environmental_category": "B - Limited",
      "industry": "other",
      "project_id": 15852,
      "project_name": "Amadita Lab",
      "project_number": "49935",
      "region": "Latin America and the Caribbean",
      "status": "Pending Approval",
      "url": "https://disclosures.ifc.org/project-detail/SII/49935"
    }
  ],
  "source_url": "https://disclosuresservice.ifc.org/api/searchprovider/landingPageDetails?isLanding=1",
  "total_recent_projects": 68
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of disclosure records returned in the current response items list. |
| `total_recent_projects` | The total count of recent project disclosures available in the current feed. |
| `items[].project_id` | Internal integer identifier for the disclosure record. |
| `items[].project_number` | The public IFC project identifier string. |
| `items[].company_name` | The name of the primary company, fund, or institution associated with the project. |
| `items[].disclosed_date` | The date and time the disclosure was published, formatted as an ISO 8601 timestamp (YYYY-MM-DDTHH:MM:SS). |
| `items[].environmental_category` | The IFC environmental and social categorization rating (e.g., 'B - Limited', 'FI-2 - Limited'). |
| `items[].status` | The project lifecycle status, such as 'Pending Approval' or 'Pending Disbursement'. |
| `items[].url` | The full web URL pointing to the disclosure detail page on disclosures.ifc.org. |

### Notes

- The `category` parameter defaults to 'all' if an empty JSON object is passed.
- This endpoint provides a snapshot of the most recent landing feed items; use [ifc/search-disclosures](search-disclosures.md) to filter historically or search by specific parameters.
- You can take the `items[].project_number` from this response and pass it to [ifc/get-project-disclosure](get-project-disclosure.md) to inspect full project details.
- Data comes from International Finance Corporation Disclosures and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ifc/get-latest-disclosures.json`](../../../catalog/models/ifc/get-latest-disclosures.json) · Store page: https://www.sandbase.ai/model/ifc/get-latest-disclosures
