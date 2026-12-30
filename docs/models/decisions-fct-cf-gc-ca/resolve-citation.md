# Federal Court of Canada Decisions Resolve Citation API: pricing, parameters and code examples

`decisions-fct-cf-gc-ca/resolve-citation` · data API · Federal Court of Canada Decisions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-court-of-canada-decisions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-fct-cf-gc-ca%2Fresolve-citation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a citation or docket number from a brief, an article or another judgment into an item id, then read the decision with get_decision.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-fct-cf-gc-ca%2Fresolve-citation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-fct-cf-gc-ca%2Fresolve-citation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-fct-cf-gc-ca/resolve-citation", "citation": "2026 FC 1296"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-fct-cf-gc-ca/resolve-citation', {'citation': '2026 FC 1296'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-fct-cf-gc-ca/resolve-citation", {
  "citation": "2026 FC 1296"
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
	result, err := c.Run(ctx, "decisions-fct-cf-gc-ca/resolve-citation", sandbase.Params{
		"citation": "2026 FC 1296",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-fct-cf-gc-ca/resolve-citation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `citation` | string | yes | Neutral citation, report citation or file number.  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Recent decisions often exist only in English until the Court posts the French version.  |

## Details

This API resolves Federal Court of Canada citations and docket numbers to their corresponding court decisions. It takes a neutral citation, report citation, or court file number along with an optional language parameter. The response provides matching decision records with unique item IDs, case titles, judgment dates, and direct document links.

### Use cases

- Convert neutral citations from legal briefs into item IDs for automated decision retrieval.
- Retrieve all decisions and orders issued under a specific immigration or general court file number.
- Verify citation references found in legal articles against official court records.
- Obtain direct PDF download links for specific judgment citations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-fct-cf-gc-ca/resolve-citation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"citation": "2026 FC 1296"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `citation` | string | Yes | Neutral citation, report citation or file number. |
| `language` | string | No | Page language: 'en' (default) or 'fr'. Recent decisions often exist only in English until the Court posts the French version. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "citation": "2026 FC 1296",
  "count": 1,
  "language": "en",
  "matches": [
    {
      "decision_date": "2026-10-23",
      "document_language": "en",
      "item_id": 531684,
      "neutral_citation": "2026 FC 1296",
      "pdf_url": "https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/531684/1/document.do",
      "report_citation": null,
      "snippet": null,
      "title": "Kidane v. Canada (Citizenship and Immigration)",
      "url": "https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/item/531684/index.do"
    }
  ],
  "observed_at_ms": 1798441498270,
  "source_url": "https://decisions.fct-cf.gc.ca/fc-cf/en/d/s/index.do?cont=&ref=2026+FC+1296&d1=&d2=&p=&col=54&su=&or="
}
```

### Response fields

| Field | Meaning |
|---|---|
| `citation` | The citation or court file number submitted in the request. |
| `count` | The total number of decision records matching the query. |
| `matches[].item_id` | The unique integer identifier assigned to the decision by the court portal. |
| `matches[].title` | The style of cause or case name of the decision. |
| `matches[].decision_date` | The date the decision was issued, formatted as YYYY-MM-DD. |
| `matches[].neutral_citation` | The official neutral citation string assigned to the ruling. |
| `matches[].url` | The web URL pointing to the decision page on the court portal. |
| `matches[].pdf_url` | The direct URL to the PDF version of the decision document. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the resolution was performed. |

### Notes

- A neutral citation (such as '2026 FC 1296' or '2026 CF 1296') returns a single exact match, while a court file number (such as 'IMM-10290-25') returns all decisions associated with that docket.
- Use the returned `item_id` with [decisions-fct-cf-gc-ca/get-decision](get-decision.md) to retrieve the full text and detailed metadata for a case.
- The `language` parameter defaults to 'en'; French versions ('fr') of recent decisions may not appear until the court publishes the translation.
- Data comes from Federal Court of Canada Decisions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-fct-cf-gc-ca/resolve-citation.json`](../../../catalog/models/decisions-fct-cf-gc-ca/resolve-citation.json) · Store page: https://www.sandbase.ai/model/decisions-fct-cf-gc-ca/resolve-citation
