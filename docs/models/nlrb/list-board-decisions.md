# National Labor Relations Board List Board Decisions API: pricing, parameters and code examples

`nlrb/list-board-decisions` · data API · National Labor Relations Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-labor-relations-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nlrb%2Flist-board-decisions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing recent National Labor Relations Board published decisions or filtering them by keyword.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nlrb%2Flist-board-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nlrb%2Flist-board-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nlrb/list-board-decisions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nlrb/list-board-decisions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nlrb/list-board-decisions", {});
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
	result, err := c.Run(ctx, "nlrb/list-board-decisions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nlrb/list-board-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based page index (default 0).  |
| `limit` | number |  | Maximum items to return from the page (default 20, max 50).  |
| `query` | string |  | Optional substring filter matched against case name, citation, or case number.  |
| `continuation` | string |  | Opaque page cursor from a previous call.  |

## Details

Returns a paginated list of published decisions from the National Labor Relations Board, including citations, case identifiers, and direct document links. All request parameters are optional, allowing callers to browse recent decisions or filter by text match across case details.

### Use cases

- Monitoring newly published NLRB decisions and downloading their official decision documents.
- Searching published board decisions associated with a specific employer name or case number.
- Tracking legal precedents by querying specific NLRB volume and decision citations.
- Auditing recent decision output and issuance dates for labor law compliance research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nlrb/list-board-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque page cursor from a previous call. |
| `limit` | number | No | Maximum items to return from the page (default 20, max 50). |
| `page` | number | No | Zero-based page index (default 0). |
| `query` | string | No | Optional substring filter matched against case name, citation, or case number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "1",
  "has_next_page": true,
  "items": [
    {
      "case_name": "Clean Harbors Environmental Services, Inc.",
      "case_number": "32-CA-370552",
      "case_url": "https://www.nlrb.gov/case/32-CA-370552",
      "citation": "375 NLRB No. 82",
      "document_url": "https://apps.nlrb.gov/link/document.aspx/09031d458444980d",
      "issuance_date": "12/23/2026"
    }
  ],
  "page": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | Opaque cursor string used to request the next page of results. |
| `has_next_page` | Boolean indicating whether additional decision records exist after the current page. |
| `items[].case_name` | Official title or respondent name of the case. |
| `items[].case_number` | Unique NLRB tracking identifier for the case, formatted with region, case type, and docket digits. |
| `items[].case_url` | Web URL pointing to the full case record on the NLRB website. |
| `items[].citation` | Official NLRB reporter volume and decision number citation, such as '375 NLRB No. 82'. |
| `items[].document_url` | Direct URL linking to the PDF or official decision document file. |
| `items[].issuance_date` | Date the decision was issued, formatted as MM/DD/YYYY. |
| `page` | Zero-based index of the current page returned. |

### Notes

- Results support pagination via the zero-based `page` index, an opaque `continuation` cursor, and a configurable `limit` up to 50 (default is 20).
- The `query` parameter performs a substring search matched against the case name, citation, or case number.
- To retrieve comprehensive case details or historical filings using a case number found in these results, use [nlrb/get-case](get-case.md).
- Data comes from National Labor Relations Board and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nlrb/list-board-decisions.json`](../../../catalog/models/nlrb/list-board-decisions.json) · Store page: https://www.sandbase.ai/model/nlrb/list-board-decisions
