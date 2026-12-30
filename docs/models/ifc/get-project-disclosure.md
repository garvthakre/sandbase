# International Finance Corporation Disclosures Get Project Disclosure API: pricing, parameters and code examples

`ifc/get-project-disclosure` · data API · International Finance Corporation Disclosures · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/international-finance-corporation-disclosures.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ifc%2Fget-project-disclosure#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting complete details, sponsor, budget, ESG categorization, and description for a known IFC project number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ifc%2Fget-project-disclosure#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ifc%2Fget-project-disclosure#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ifc/get-project-disclosure", "project_number": "49609"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ifc/get-project-disclosure', {'project_number': '49609'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ifc/get-project-disclosure", {
  "project_number": "49609"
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
	result, err := c.Run(ctx, "ifc/get-project-disclosure", sandbase.Params{
		"project_number": "49609",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ifc/get-project-disclosure` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `project_number` | string | yes | IFC numeric project number (e.g. '36142' or '49609').  |

## Details

This API retrieves detailed metadata and disclosed documentation for a specific International Finance Corporation (IFC) project. It requires an IFC project number as an input and returns information such as sector, status, environmental categorization, and document links.

### Use cases

- Reviewing environmental and social impact rationales and categorizations for ESG compliance checks.
- Extracting sponsor profiles, regional exposure, and sector categories for development finance research.
- Monitoring the approval status and disclosure timeline of an individual IFC investment or advisory project.
- Fetching direct links to official documents like the Summary of Investment Information (SII) and Environmental and Social Review Summary (ESRS).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ifc/get-project-disclosure" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"project_number": "49609"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `project_number` | string | Yes | IFC numeric project number (e.g. '36142' or '49609'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "approval_date": null,
  "company_name": "Bayer Aktiengesellschaft",
  "country": "Eastern Europe Subregion",
  "disclosed_date": "2026-12-18T00:00:00Z",
  "document_count": 2,
  "documents": [
    {
      "description": "The project consists of a debt package up to €300 million from IFC to Bayer Aktiengesellschaft (Bayer AG, or the Company), representing the Company’s first s...",
      "disclosed_date": "2026-12-18T00:00:00Z",
      "document_type": "Summary of Investment Information (AIP Policy 2012)",
      "environmental_rationale": "This is a Category B project according to IFC’s 2012 Policy on Environmental and Social Sustainability as this investment will have limited adverse E&amp;S r...",
      "investment": null,
      "location": "Ukraine, Romania, and Poland.&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#...",
      "sponsor": "Bayer AG is a global life sciences company headquartered in Germany. It is publicly listed with no controlling shareholder.&#xa0;&#xa0;&#xa0;&#xa0;&#xa0;&#xa...",
      "url": "https://disclosures.ifc.org/project-detail/SII/49609"
    }
  ],
  "environmental_category": "B - Limited",
  "estimated_total_budget": null,
  "industry": "other",
  "project_id": 15845,
  "project_name": "Bayer Ukraine",
  "project_number": "49609",
  "project_type": "Investment",
  "region": "Europe",
  "sector": "A-AJ - Other (Agriculture and Forestry)",
  "source_url": "https://webapi.worldbank.org/aemsite/ifc-disclosure-search",
  "status": "Pending"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `project_number` | The numeric identifier assigned to the IFC project, represented as a string. |
| `project_name` | The official title or label of the IFC project. |
| `status` | The current development status of the project, such as 'Pending'. |
| `environmental_category` | The IFC environmental and social categorization indicating project risk level (e.g., 'B - Limited'). |
| `disclosed_date` | The timestamp when the project disclosure was published, formatted as an ISO 8601 UTC string. |
| `documents[].document_type` | The specific IFC disclosure document classification (e.g., 'Summary of Investment Information (AIP Policy 2012)'). |
| `documents[].environmental_rationale` | The narrative justification for the project's assigned environmental and social risk category. |
| `documents[].url` | The web URL pointing to the disclosure document details on the IFC portal. |

### Notes

- The `project_number` input parameter must be passed as a string (e.g., '49609').
- Fields such as `approval_date`, `estimated_total_budget`, and document-level metadata fields like `sponsor` or `location` can be null if data is unassigned or not applicable.
- To locate project numbers by keyword or filter, use [ifc/search-disclosures](search-disclosures.md), or monitor newly posted projects using [ifc/get-latest-disclosures](get-latest-disclosures.md).
- Data comes from International Finance Corporation Disclosures and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ifc/get-project-disclosure.json`](../../../catalog/models/ifc/get-project-disclosure.json) · Store page: https://www.sandbase.ai/model/ifc/get-project-disclosure
