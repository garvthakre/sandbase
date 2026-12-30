# Supreme Court of Canada Judgments Resolve Citation API: pricing, parameters and code examples

`decisions-scc-csc-ca/resolve-citation` · data API · Supreme Court of Canada Judgments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-canada-judgments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-scc-csc-ca%2Fresolve-citation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a citation found in a brief, article or another judgment into the decision record, then read it with get_decision.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-scc-csc-ca%2Fresolve-citation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-scc-csc-ca%2Fresolve-citation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-scc-csc-ca/resolve-citation", "citation": "2007 SCC 41"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-scc-csc-ca/resolve-citation', {'citation': '2007 SCC 41'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-scc-csc-ca/resolve-citation", {
  "citation": "2007 SCC 41"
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
	result, err := c.Run(ctx, "decisions-scc-csc-ca/resolve-citation", sandbase.Params{
		"citation": "2007 SCC 41",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-scc-csc-ca/resolve-citation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `citation` | string | yes | Neutral citation ('2007 SCC 41'), SCR citation ('[2007] 3 SCR 129' or '[2007] 3 S.C.R. 129') or docket number ('31227').  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Every judgment is published in both official languages.  |

## Details

The Supreme Court of Canada Judgments Resolve Citation API resolves Canadian Supreme Court citations or docket numbers into judgment metadata and document identifiers. It requires a citation string—such as a neutral citation, SCR citation, or docket number—and accepts an optional language parameter. The resulting data provides matching decision records, item IDs, and URLs for direct access to full judgment texts.

### Use cases

- Look up the internal item ID for a citation found in a legal brief to fetch full decision details using [decisions-scc-csc-ca/get-decision](get-decision.md).
- Convert legacy Supreme Court Reports (SCR) volume citations into modern neutral citations.
- Resolve Supreme Court of Canada docket numbers into official case titles and judgment dates.
- Locate official PDF download links and web URLs for cited case law.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-scc-csc-ca/resolve-citation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"citation": "2007 SCC 41"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `citation` | string | Yes | Neutral citation ('2007 SCC 41'), SCR citation ('[2007] 3 SCR 129' or '[2007] 3 S.C.R. 129') or docket number ('31227'). |
| `language` | string | No | Page language: 'en' (default) or 'fr'. Every judgment is published in both official languages. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "citation": "2007 SCC 41",
  "count": 1,
  "language": "en",
  "matches": [
    {
      "decision_date": "2007-10-04",
      "item_id": 2382,
      "neutral_citation": "2007 SCC 41",
      "pdf_url": "https://decisions.scc-csc.ca/scc-csc/scc-csc/en/2382/1/document.do",
      "report_citation": "[2007] 3 SCR 129",
      "subjects": [
        "Professional law"
      ],
      "title": "Hill v. Hamilton-Wentworth Regional Police Services Board",
      "url": "https://decisions.scc-csc.ca/scc-csc/scc-csc/en/item/2382/index.do"
    }
  ],
  "observed_at_ms": 1798441719835,
  "source_url": "https://decisions.scc-csc.ca/scc-csc/en/d/s/index.do?cont=&ref=2007+SCC+41&d1=&d2=&p=&col=1&su=&or="
}
```

### Response fields

| Field | Meaning |
|---|---|
| `citation` | The input citation or docket number submitted for resolution. |
| `count` | The total number of judgment matches found for the provided citation. |
| `language` | The language code used for the query and returned results, such as 'en' or 'fr'. |
| `matches[].item_id` | The internal integer identifier for the judgment on the SCC decision portal, usable with [decisions-scc-csc-ca/get-decision](get-decision.md). |
| `matches[].title` | The official style of cause or case title. |
| `matches[].decision_date` | The date the decision was rendered, formatted as YYYY-MM-DD. |
| `matches[].neutral_citation` | The official neutral citation assigned to the judgment, such as '2007 SCC 41'. |
| `matches[].report_citation` | The official Supreme Court Reports citation, such as '[2007] 3 SCR 129'. |
| `matches[].subjects[]` | Legal subject classifications assigned to the judgment. |
| `matches[].pdf_url` | The direct URL to download the decision document in PDF format. |

### Notes

- Supported citation formats include neutral citations (e.g., '2007 SCC 41'), SCR print citations (e.g., '[2007] 3 SCR 129'), and docket numbers (e.g., '31227').
- Results can be requested in English ('en') or French ('fr'), reflecting Canada's official bilingual court records.
- If a citation is invalid or cannot be resolved to an existing judgment, the API returns a not found response with an empty matches list.
- Use the returned `matches[].item_id` to retrieve complete decision text and metadata via [decisions-scc-csc-ca/get-decision](get-decision.md).
- Data comes from Supreme Court of Canada Judgments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-scc-csc-ca/resolve-citation.json`](../../../catalog/models/decisions-scc-csc-ca/resolve-citation.json) · Store page: https://www.sandbase.ai/model/decisions-scc-csc-ca/resolve-citation
