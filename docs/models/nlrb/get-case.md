# National Labor Relations Board Case Details API: pricing, parameters and code examples

`nlrb/get-case` · data API · National Labor Relations Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-labor-relations-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nlrb%2Fget-case#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting an NLRB case docket, filing date, status, assigned region, docket filings, and participants.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nlrb%2Fget-case#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nlrb%2Fget-case#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nlrb/get-case", "case_number": "03-CA-306479"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nlrb/get-case', {'case_number': '03-CA-306479'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nlrb/get-case", {
  "case_number": "03-CA-306479"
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
	result, err := c.Run(ctx, "nlrb/get-case", sandbase.Params{
		"case_number": "03-CA-306479",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nlrb/get-case` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `case_number` | string | yes | NLRB case number (for example '03-CA-306479') or full nlrb.gov case URL.  |

## Details

This API retrieves complete metadata, docket activity, and participant records for a specific National Labor Relations Board (NLRB) case. It requires a single parameter, case_number, which accepts either a standard NLRB case number or a direct nlrb.gov case URL. The response includes case status, filing date, regional assignment, and download links for docket filings.

### Use cases

- Tracking docket filings, exceptions, and board decisions for an ongoing labor dispute.
- Retrieving direct download links to official NLRB case filings and briefs.
- Identifying legal representatives and designated employers associated with unfair labor practice charges.
- Auditing procedural timelines and status changes within specific NLRB regional offices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nlrb/get-case" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"case_number": "03-CA-306479"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `case_number` | string | Yes | NLRB case number (for example '03-CA-306479') or full nlrb.gov case URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "case_name": "Lancaster Coffee Company",
  "case_number": "03-CA-306479",
  "date_filed": "11/03/2022",
  "docket_activity": [
    {
      "date": "09/30/2026",
      "document": "Board Decision",
      "document_url": "https://apps.nlrb.gov/link/document.aspx/09031d458437f9a5",
      "filed_by": "NLRB - Board"
    }
  ],
  "location": "Lancaster (Town), NY",
  "participants": [
    {
      "address": "210 N. Forest Road Ste 301 Buffalo, NY 14068",
      "participant": "Charged Party / Respondent Legal Representative Wright, Rachel Tiveron Law",
      "phone": "(716)932-6559"
    }
  ],
  "region_assigned": "Region 03, Buffalo, New York",
  "status": "Open",
  "url": "https://www.nlrb.gov/case/03-CA-306479"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `case_name` | The title of the case, typically named after the employer or union involved. |
| `case_number` | The unique NLRB identifier assigned to the case (for example, '03-CA-306479'). |
| `date_filed` | The initial case filing date, formatted as MM/DD/YYYY. |
| `status` | The current administrative state of the case, such as 'Open'. |
| `region_assigned` | The specific NLRB regional office handling the matter, including region number and city. |
| `docket_activity[].document` | The formal title or classification of the docket filing. |
| `docket_activity[].document_url` | The direct HTTPS URL to view or download the filed document. |
| `docket_activity[].filed_by` | The party or administrative body that submitted the docket item. |
| `participants[].participant` | The role, representation status, and full name of the participating entity or legal counsel. |

### Notes

- The `case_number` parameter accepts both plain identifier strings (like '03-CA-306479') and full URLs matching 'https://www.nlrb.gov/case/...'.
- All dates within the case details and docket activity entries follow the MM/DD/YYYY format.
- To find case numbers by employer name, location, or date range before requesting details, use [nlrb/search-cases](search-cases.md).
- Data comes from National Labor Relations Board and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nlrb/get-case.json`](../../../catalog/models/nlrb/get-case.json) · Store page: https://www.sandbase.ai/model/nlrb/get-case
