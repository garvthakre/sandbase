# Supreme Court of Canada Judgments Search Decisions API: pricing, parameters and code examples

`decisions-scc-csc-ca/search-decisions` · data API · Supreme Court of Canada Judgments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-canada-judgments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-scc-csc-ca%2Fsearch-decisions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Supreme Court of Canada cases on a legal topic ('duty of care police investigation', 'Charter section 8 search') or by party name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-scc-csc-ca%2Fsearch-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-scc-csc-ca%2Fsearch-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-scc-csc-ca/search-decisions", "query": "duty of care"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-scc-csc-ca/search-decisions', {'query': 'duty of care'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-scc-csc-ca/search-decisions", {
  "query": "duty of care"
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
	result, err := c.Run(ctx, "decisions-scc-csc-ca/search-decisions", sandbase.Params{
		"query": "duty of care",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-scc-csc-ca/search-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 25 per page (default 1); the next page number is the continuation cursor.  |
| `sort` | string |  | 'relevance' (default) or 'date' (newest first).  |
| `query` | string | yes | Words to find in the judgments; the site's syntax applies (quotes for a phrase).  |
| `date_to` | string |  | Latest judgment date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Every judgment is published in both official languages.  |
| `date_from` | string |  | Earliest judgment date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |

## Details

This API performs full-text searches across Supreme Court of Canada judgments hosted on decisions.scc-csc.ca. It accepts text search terms alongside optional date filters and sorting preferences, returning up to 25 judgment records per page with a total hit count. Each record includes case titles, citations, publication dates, subject tags, and document links.

### Use cases

- Search for landmark rulings on specific legal doctrines such as duty of care or warrantless search powers.
- Find historical judgments involving a named party, corporation, or government body.
- Track Supreme Court rulings issued within a defined date range, sorted from newest to oldest.
- Retrieve the internal item identifiers and official citations required to fetch full judgment text.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-scc-csc-ca/search-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "duty of care"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | Earliest judgment date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `date_to` | string | No | Latest judgment date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `language` | string | No | Page language: 'en' (default) or 'fr'. Every judgment is published in both official languages. |
| `page` | number | No | Result page, 25 per page (default 1); the next page number is the continuation cursor. |
| `query` | string | Yes | Words to find in the judgments; the site's syntax applies (quotes for a phrase). |
| `sort` | string | No | 'relevance' (default) or 'date' (newest first). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date_from": null,
  "date_to": null,
  "language": "en",
  "observed_at_ms": 1798441721534,
  "page": 1,
  "query": "duty of care",
  "results": [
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
  "sort": "relevance",
  "source_url": "https://decisions.scc-csc.ca/scc-csc/en/d/s/index.do?cont=duty+of+care&ref=&d1=&d2=&p=&col=1&su=&or=",
  "total": 1462
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of decisions matching the search parameters across all pages. |
| `page` | Current page number returned in the response, starting at 1. |
| `results[].item_id` | Unique integer identifier assigned to the decision on the Court's database. |
| `results[].title` | Style of cause or case name for the decision. |
| `results[].decision_date` | Date the judgment was rendered, formatted as YYYY-MM-DD. |
| `results[].neutral_citation` | Official neutral citation assigned to the judgment, such as '2007 SCC 41'. |
| `results[].report_citation` | Print citation in the Canada Supreme Court Reports (SCR), or null if unassigned. |
| `results[].subjects` | Array of legal topic strings categorized by the Court, which may be empty. |
| `results[].pdf_url` | Direct URL to download the official judgment PDF. |
| `results[].url` | Web page URL for the judgment record on decisions.scc-csc.ca. |

### Notes

- Date filters `date_from` and `date_to` must strictly follow the YYYY-MM-DD format.
- Results are paginated at 25 items per page; advance through the record set by incrementing the `page` parameter.
- Phrases can be enclosed in double quotes within the `query` string to match exact word sequences.
- Use [decisions-scc-csc-ca/get-decision](get-decision.md) with a returned `item_id` to read the full judgment text, or [decisions-scc-csc-ca/resolve-citation](resolve-citation.md) if you already possess an exact SCR or neutral citation.
- Data comes from Supreme Court of Canada Judgments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-scc-csc-ca/search-decisions.json`](../../../catalog/models/decisions-scc-csc-ca/search-decisions.json) · Store page: https://www.sandbase.ai/model/decisions-scc-csc-ca/search-decisions
