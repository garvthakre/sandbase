# Supreme Court of the United States List Slip Opinions API: pricing, parameters and code examples

`supremecourt/list-slip-opinions` · data API · Supreme Court of the United States · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-the-united-states.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=supremecourt%2Flist-slip-opinions#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Use when retrieving Supreme Court slip opinions, citations, authoring justices, decision dates, and PDF links for a term.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=supremecourt%2Flist-slip-opinions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=supremecourt%2Flist-slip-opinions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "supremecourt/list-slip-opinions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('supremecourt/list-slip-opinions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("supremecourt/list-slip-opinions", {});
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
	result, err := c.Run(ctx, "supremecourt/list-slip-opinions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/supremecourt/list-slip-opinions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `term` | string |  | Two-digit October Term code (e.g. '24' for OT 2024, '25' for OT 2025) or four-digit year ('2024'). Defaults to '25'.  |
| `limit` | number |  | Maximum number of slip opinions to return. Defaults to 50.  |
| `query` | string |  | Optional case-insensitive filter matched against case name, docket number, citation, or summary.  |

## Details

This API returns U.S. Supreme Court slip opinions for a designated October Term, including case titles, citations, authoring justices, issue dates, summaries, and PDF download links. Requests accept an optional term identifier, a case-insensitive query string to filter records, and a maximum count limit. If no term is specified, the endpoint defaults to term 25.

### Use cases

- Tracking newly published Supreme Court slip opinions and emergency stay rulings for the current term.
- Searching for recent decisions using a docket number or keywords matched against case names and summaries.
- Downloading official slip opinion PDF documents to index into a legal research database.
- Auditing opinions by authoring justice code, such as identifying per curiam rulings across a term.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/supremecourt/list-slip-opinions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of slip opinions to return. Defaults to 50. |
| `query` | string | No | Optional case-insensitive filter matched against case name, docket number, citation, or summary. |
| `term` | string | No | Two-digit October Term code (e.g. '24' for OT 2024, '25' for OT 2025) or four-digit year ('2024'). Defaults to '25'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "author": "PC",
      "case_name": "People Not Politicians v. Onder",
      "citation": "609 U.S. 1106",
      "date": "9/25/26",
      "docket": "26A388",
      "pdf_url": "https://www.supremecourt.gov/opinions/25pdf/609us2r73_k5fm.pdf",
      "seq": "73",
      "summary": "The Court grants the application for stay, and the prior stay entered by this Court on September 10, 2026, likewise remains in effect pending any further ord..."
    }
  ],
  "source_url": "https://www.supremecourt.gov/opinions/slipopinion/25",
  "term": "25",
  "total_count": 74
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of slip opinion records matching the query parameters. |
| `items[].case_name` | Official title of the case. |
| `items[].citation` | Preliminary United States Reports volume and page citation. |
| `items[].date` | Date the slip opinion was released, formatted as M/D/YY. |
| `items[].docket` | Supreme Court docket number for the case. |
| `items[].author` | Authoring justice or opinion designation, such as 'PC' for Per Curiam. |
| `items[].pdf_url` | Direct URL to the official slip opinion PDF file. |
| `items[].summary` | Brief summary of the opinion holding or action taken. |
| `term` | The October Term code associated with the returned opinions. |
| `total_count` | Total count of slip opinions available for the selected term. |

### Notes

- The `term` parameter accepts either a two-digit code (such as '24' or '25') or a four-digit year ('2024'), defaulting to '25'.
- Results can be restricted using `limit`, which defaults to returning up to 50 records.
- You can look up the complete procedural history for an opinion's `docket` string using [supremecourt/get-docket](get-docket.md).
- Data comes from Supreme Court of the United States and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/supremecourt/list-slip-opinions.json`](../../../catalog/models/supremecourt/list-slip-opinions.json) · Store page: https://www.sandbase.ai/model/supremecourt/list-slip-opinions
