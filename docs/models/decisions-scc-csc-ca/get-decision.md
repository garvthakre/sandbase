# Supreme Court of Canada Judgments Get Decision API: pricing, parameters and code examples

`decisions-scc-csc-ca/get-decision` · data API · Supreme Court of Canada Judgments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-canada-judgments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-scc-csc-ca%2Fget-decision#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read what the Court held and why, quote a paragraph, or get a judgment's citations, docket and panel.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-scc-csc-ca%2Fget-decision#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-scc-csc-ca%2Fget-decision#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-scc-csc-ca/get-decision", "item_id": 2382}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-scc-csc-ca/get-decision', {'item_id': 2382})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-scc-csc-ca/get-decision", {
  "item_id": 2382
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
	result, err := c.Run(ctx, "decisions-scc-csc-ca/get-decision", sandbase.Params{
		"item_id": 2382,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-scc-csc-ca/get-decision` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A decision URL instead of item_id, e.g. https://decisions.scc-csc.ca/scc-csc/scc-csc/en/item/2382/index.do (scc-csc.lexum.com links work too).  |
| `offset` | number |  | Character offset into the reasons (default 0); use the continuation cursor.  |
| `item_id` | number |  | Decisia item id, from the other functions or a decision URL (/item/2382/).  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Every judgment is published in both official languages.  |
| `max_chars` | number |  | Most characters of reasons to return (default 30000).  |

## Details

This API retrieves a single Supreme Court of Canada judgment by its numeric item ID or decision URL. It returns case metadata—including citations, docket number, presiding judges, and filing links—alongside the plain text of the reasons for judgment. Input requires either an item_id or a direct decision URL, with optional pagination parameters for reading the text in chunks.

### Use cases

- Extract the official reasons for judgment as plain text to analyze legal holdings or cite specific paragraphs.
- Retrieve core case metadata including neutral citations, Supreme Court Reports citations, and docket numbers.
- Identify the panel of presiding judges and the originating jurisdiction for a specific appeal.
- Fetch direct links to official court resources like the case dossier and the judgment PDF.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-scc-csc-ca/get-decision" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_id": 2382}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | number | No | Decisia item id, from the other functions or a decision URL (/item/2382/). |
| `language` | string | No | Page language: 'en' (default) or 'fr'. Every judgment is published in both official languages. |
| `max_chars` | number | No | Most characters of reasons to return (default 30000). |
| `offset` | number | No | Character offset into the reasons (default 0); use the continuation cursor. |
| `url` | string | No | A decision URL instead of item_id, e.g. https://decisions.scc-csc.ca/scc-csc/scc-csc/en/item/2382/index.do (scc-csc.lexum.com links work too). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "case_information_url": "https://www.scc-csc.ca/cases-dossiers/search-recherche/31227/",
  "collection": "Supreme Court Judgments",
  "decision_date": "2007-10-04",
  "docket_number": "31227",
  "item_id": 2382,
  "judges": [
    "McLachlin, Beverley"
  ],
  "language": "en",
  "neutral_citation": "2007 SCC 41",
  "observed_at_ms": 1798442915359,
  "on_appeal_from": "Ontario",
  "pdf_url": "https://decisions.scc-csc.ca/scc-csc/scc-csc/en/2382/1/document.do",
  "reasons_offset": 0,
  "reasons_text": "The judgment of McLachlin C.J. and Binnie, LeBel, Deschamps, Fish and Abella JJ. was delivered by\nThe Chief Justice —\nI. Introduction\n1 The police must inves...",
  "reasons_total_chars": 156661,
  "report_citation": "[2007] 3 SCR 129",
  "source_url": "https://decisions.scc-csc.ca/scc-csc/scc-csc/en/item/2382/index.do",
  "subjects": [
    "Professional law"
  ],
  "title": "Hill v. Hamilton-Wentworth Regional Police Services Board"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_id` | The numeric Decisia identifier for the decision. |
| `title` | The style of cause or official title of the legal action. |
| `decision_date` | The date the judgment was released, formatted as YYYY-MM-DD. |
| `neutral_citation` | The official neutral citation assigned to the decision (e.g., '2007 SCC 41'). |
| `report_citation` | The Canada Supreme Court Reports (SCR) volume and page citation. |
| `judges[]` | A list of judges who heard the case, formatted as 'Lastname, Firstname'. |
| `reasons_text` | The plain text slice of the court's reasons for judgment starting from reasons_offset. |
| `reasons_total_chars` | The total character count across the full reasons for judgment. |
| `reasons_offset` | The character index where the current chunk of reasons_text begins. |
| `pdf_url` | A direct URL to download the official PDF version of the judgment. |

### Notes

- Locate the required item ID using [decisions-scc-csc-ca/search-decisions](search-decisions.md), [decisions-scc-csc-ca/list-decisions](list-decisions.md), or [decisions-scc-csc-ca/resolve-citation](resolve-citation.md).
- Reasons are paginated by character count using max_chars (default 30,000) and offset; increment offset using the previous length to stream longer decisions.
- Judgments are available in both official languages by setting language to 'en' (default) or 'fr'.
- The returned text excludes editorial headnotes, counsel lists, and cited authorities.
- Data comes from Supreme Court of Canada Judgments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-scc-csc-ca/get-decision.json`](../../../catalog/models/decisions-scc-csc-ca/get-decision.json) · Store page: https://www.sandbase.ai/model/decisions-scc-csc-ca/get-decision
