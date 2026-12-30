# International Finance Corporation Disclosures Search Disclosures API: pricing, parameters and code examples

`ifc/search-disclosures` · data API · International Finance Corporation Disclosures · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/international-finance-corporation-disclosures.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ifc%2Fsearch-disclosures#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding IFC private-sector investments, climate/energy financings, advisory projects, or ESG disclosure documents by keyword or geography.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ifc%2Fsearch-disclosures#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ifc%2Fsearch-disclosures#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ifc/search-disclosures"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ifc/search-disclosures', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ifc/search-disclosures", {});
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
	result, err := c.Run(ctx, "ifc/search-disclosures", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ifc/search-disclosures` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `skip` | number |  | Number of records to skip for pagination (default 0).  |
| `limit` | number |  | Maximum number of disclosure records to return (default 10, max 50).  |
| `query` | string |  | Search keywords (defaults to '*' to return all matching disclosures).  |
| `region` | string |  | Optional exact Region_Description filter (e.g. 'Europe', 'Africa', 'Latin America and the Caribbean').  |
| `status` | string |  | Optional exact Status_Description filter (e.g. 'Active', 'Completed', 'Pending Signing').  |
| `country` | string |  | Optional exact Country_Description filter (e.g. 'India', 'Brazil', 'Ukraine').  |
| `industry` | string |  | Optional exact Industry_Description filter (e.g. 'Manufacturing', 'Infrastructure', 'Financial Institutions').  |
| `project_type` | string |  | Optional project type filter: Investment or Advisory.  |

## Details

This API searches International Finance Corporation (IFC) project disclosure records for investment and advisory activities. It accepts optional keyword queries along with filters for country, region, industry, project type, and status. Requests without parameters return all disclosures ordered by default settings.

### Use cases

- Track private-sector financing and advisory projects within a target country or region.
- Identify IFC investments across specific sectors such as infrastructure or financial institutions.
- Monitor newly disclosed or completed development projects using status filters.
- Retrieve direct links to official IFC disclosure documentation and environmental project briefs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ifc/search-disclosures" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Optional exact Country_Description filter (e.g. 'India', 'Brazil', 'Ukraine'). |
| `industry` | string | No | Optional exact Industry_Description filter (e.g. 'Manufacturing', 'Infrastructure', 'Financial Institutions'). |
| `limit` | number | No | Maximum number of disclosure records to return (default 10, max 50). |
| `project_type` | string | No | Optional project type filter: Investment or Advisory. |
| `query` | string | No | Search keywords (defaults to '*' to return all matching disclosures). |
| `region` | string | No | Optional exact Region_Description filter (e.g. 'Europe', 'Africa', 'Latin America and the Caribbean'). |
| `skip` | number | No | Number of records to skip for pagination (default 0). |
| `status` | string | No | Optional exact Status_Description filter (e.g. 'Active', 'Completed', 'Pending Signing'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 10,
  "items": [
    {
      "approval_date": "2013-06-26T18:30:00Z",
      "company_name": null,
      "country": "Tunisia",
      "disclosed_date": "2013-11-04T00:00:00Z",
      "document_type": "Advisory Services Project Information",
      "environmental_category": null,
      "estimated_total_budget": null,
      "industry": null,
      "project_id": 4049,
      "project_name": "Tunisia E4E ICT",
      "project_number": "599434",
      "project_type": "Advisory Services",
      "region": "Africa",
      "sector": null,
      "status": "Completed",
      "url": "https://disclosures.ifc.org/project-detail/AS/599434"
    }
  ],
  "query": "*",
  "skip": 0,
  "source_url": "https://webapi.worldbank.org/aemsite/ifc-disclosure-search",
  "total": 13089
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].project_id` | Unique internal numeric identifier for the disclosure record. |
| `items[].project_number` | Official IFC project tracking number as a string. |
| `items[].project_name` | Name or title of the investment or advisory project. |
| `items[].project_type` | Type of engagement, typically "Investment" or "Advisory Services". |
| `items[].status` | Operational state of the project, such as "Active", "Completed", or "Pending Signing". |
| `items[].approval_date` | Timestamp of project approval in ISO 8601 format. |
| `items[].disclosed_date` | Timestamp when the project disclosure was made public, in ISO 8601 format. |
| `items[].url` | Direct URL to the project disclosure overview on the IFC disclosures website. |
| `total` | Total count of records matching the query and filter criteria. |

### Notes

- Pagination is controlled using "skip" for record offset and "limit" for page size (default 10, maximum 50).
- Filter parameters such as "country", "region", "industry", and "status" require exact string matches against standard IFC terminology.
- To retrieve full project details using a known identifier, use [ifc/get-project-disclosure](get-project-disclosure.md).
- Data comes from International Finance Corporation Disclosures and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ifc/search-disclosures.json`](../../../catalog/models/ifc/search-disclosures.json) · Store page: https://www.sandbase.ai/model/ifc/search-disclosures
