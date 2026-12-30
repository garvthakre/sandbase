# Tax Court of Canada Judgments Search Decisions API: pricing, parameters and code examples

`decision-tcc-cci-gc-ca/search-decisions` · data API · Tax Court of Canada Judgments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tax-court-of-canada-judgments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decision-tcc-cci-gc-ca%2Fsearch-decisions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Tax Court of Canada cases on a tax topic ('input tax credits', 'gross negligence penalty', 'insurable employment') or by party name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decision-tcc-cci-gc-ca%2Fsearch-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decision-tcc-cci-gc-ca%2Fsearch-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decision-tcc-cci-gc-ca/search-decisions", "query": "input tax credits"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decision-tcc-cci-gc-ca/search-decisions', {'query': 'input tax credits'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decision-tcc-cci-gc-ca/search-decisions", {
  "query": "input tax credits"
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
	result, err := c.Run(ctx, "decision-tcc-cci-gc-ca/search-decisions", sandbase.Params{
		"query": "input tax credits",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decision-tcc-cci-gc-ca/search-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 25 per page (default 1); the next page number is the continuation cursor.  |
| `sort` | string |  | 'relevance' (default) or 'date' (newest first).  |
| `query` | string | yes | Words to find in the judgments; the site's syntax applies (quotes for a phrase).  |
| `date_to` | string |  | Latest judgment date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Many judgments are published in both official languages; some only in the language of the hearing.  |
| `date_from` | string |  | Earliest judgment date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |

## Details

This API performs full-text searches across Tax Court of Canada decisions published on decision.tcc-cci.gc.ca. It accepts text search terms along with optional date filters, language preferences, and sort orders, returning up to 25 matching judgments per page alongside total match counts.

### Use cases

- Search for historical Tax Court of Canada rulings concerning specific tax issues such as input tax credits or gross negligence penalties.
- Locate previous judicial decisions involving a specific taxpayer or corporate entity by searching party names.
- Track newly published tax decisions within a given date range by sorting queries by date.
- Retrieve official decision identifiers and PDF links for downstream legal citation verification.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decision-tcc-cci-gc-ca/search-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "input tax credits"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | Earliest judgment date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `date_to` | string | No | Latest judgment date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `language` | string | No | Page language: 'en' (default) or 'fr'. Many judgments are published in both official languages; some only in the language of the hearing. |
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
  "observed_at_ms": 1798473717506,
  "page": 1,
  "query": "input tax credits",
  "results": [
    {
      "decision_date": "2008-06-18",
      "item_id": 28728,
      "language": "en",
      "neutral_citation": "2008 TCC 360",
      "pdf_url": "https://decision.tcc-cci.gc.ca/tcc-cci/decisions/en/28728/1/document.do",
      "subjects": [
        "Part IX of the Excise Tax Act (GST)"
      ],
      "title": "Engleburn Services Inc. v. The Queen",
      "url": "https://decision.tcc-cci.gc.ca/tcc-cci/decisions/en/item/28728/index.do"
    }
  ],
  "sort": "relevance",
  "source_url": "https://decision.tcc-cci.gc.ca/tcc-cci/en/d/s/index.do?cont=input+tax+credits&ref=&d1=&d2=&p=&col=52&su=&or=",
  "total": 1053
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page index of the returned search results. |
| `total` | The total number of decisions matching the search query across all pages. |
| `results[].item_id` | The unique integer identifier for the decision record. |
| `results[].title` | The style of cause or official title of the legal proceedings. |
| `results[].decision_date` | The date the judgment was rendered, formatted as YYYY-MM-DD. |
| `results[].neutral_citation` | The standard neutral citation string for the case, or null if unassigned. |
| `results[].subjects[]` | Statutory provisions or legal subject classifications associated with the ruling. |
| `results[].url` | The direct web URL to the HTML version of the decision. |
| `results[].pdf_url` | The direct web URL to download the judgment in PDF format, or null if unavailable. |

### Notes

- Exact phrase searches can be executed by enclosing query terms in double quotes.
- Pagination uses 1-based indexing and returns 25 results per page; pass incremented values to the page parameter to fetch subsequent results.
- Date parameters ('date_from' and 'date_to') require strings strictly matching the YYYY-MM-DD format.
- To read the complete text of a discovered decision using its item ID, use [decision-tcc-cci-gc-ca/get-decision](get-decision.md), or use [decision-tcc-cci-gc-ca/resolve-citation](resolve-citation.md) when looking up an exact citation or docket number.
- Data comes from Tax Court of Canada Judgments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decision-tcc-cci-gc-ca/search-decisions.json`](../../../catalog/models/decision-tcc-cci-gc-ca/search-decisions.json) · Store page: https://www.sandbase.ai/model/decision-tcc-cci-gc-ca/search-decisions
