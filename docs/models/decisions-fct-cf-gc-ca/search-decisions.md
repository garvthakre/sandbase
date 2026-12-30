# Federal Court of Canada Decisions Search Decisions API: pricing, parameters and code examples

`decisions-fct-cf-gc-ca/search-decisions` · data API · Federal Court of Canada Decisions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-court-of-canada-decisions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-fct-cf-gc-ca%2Fsearch-decisions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Federal Court cases on a legal topic ('procedural fairness', 'humanitarian and compassionate', 'patent infringement') or by party name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-fct-cf-gc-ca%2Fsearch-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-fct-cf-gc-ca%2Fsearch-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-fct-cf-gc-ca/search-decisions", "query": "procedural fairness"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-fct-cf-gc-ca/search-decisions', {'query': 'procedural fairness'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-fct-cf-gc-ca/search-decisions", {
  "query": "procedural fairness"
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
	result, err := c.Run(ctx, "decisions-fct-cf-gc-ca/search-decisions", sandbase.Params{
		"query": "procedural fairness",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-fct-cf-gc-ca/search-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 25 per page (default 1); the next page number is the continuation cursor.  |
| `sort` | string |  | 'relevance' (default) or 'date' (newest first).  |
| `query` | string | yes | Words to find in the decisions; the site's syntax applies (quotes for a phrase).  |
| `date_to` | string |  | Latest decision date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Recent decisions often exist only in English until the Court posts the French version.  |
| `date_from` | string |  | Earliest decision date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |

## Details

This API performs full-text searches across Federal Court of Canada decisions and returns matching cases with citations, snippets, and document URLs. Requests accept keyword queries alongside optional date ranges, page numbers, language filters, and sorting criteria. Responses return up to 25 records per page along with the total count of matching decisions.

### Use cases

- Searching for court precedents on specific legal topics such as procedural fairness or patent infringement.
- Locating decisions involving a specific applicant, corporate entity, or government minister by name.
- Tracking newly issued Federal Court rulings within a specific calendar window using date filters.
- Gathering decision identifiers and document links for automated legal research pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-fct-cf-gc-ca/search-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "procedural fairness"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | Earliest decision date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `date_to` | string | No | Latest decision date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `language` | string | No | Page language: 'en' (default) or 'fr'. Recent decisions often exist only in English until the Court posts the French version. |
| `page` | number | No | Result page, 25 per page (default 1); the next page number is the continuation cursor. |
| `query` | string | Yes | Words to find in the decisions; the site's syntax applies (quotes for a phrase). |
| `sort` | string | No | 'relevance' (default) or 'date' (newest first). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date_from": null,
  "date_to": null,
  "language": "en",
  "observed_at_ms": 1798441499714,
  "page": 1,
  "query": "procedural fairness",
  "results": [
    {
      "decision_date": "2026-01-09",
      "document_language": "en",
      "item_id": 529659,
      "neutral_citation": "2026 FC 30",
      "pdf_url": "https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/529659/1/document.do",
      "report_citation": null,
      "snippet": "[11] The Respondent states that the issuance of a procedural fairness letter expressing concern with the genuineness of the Bank Statement was sufficient to ...",
      "title": "Agyemang v. Canada (Citizenship and Immigration)",
      "url": "https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/item/529659/index.do"
    }
  ],
  "sort": "relevance",
  "source_url": "https://decisions.fct-cf.gc.ca/fc-cf/en/d/s/index.do?cont=procedural+fairness&ref=&d1=&d2=&p=&col=54&su=&or=",
  "total": 14451
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total count of court decisions matching the search query across all pages. |
| `page` | The current page number returned in the response. |
| `results[].item_id` | The unique numerical identifier for the decision record. |
| `results[].title` | The style of cause or case title, identifying the parties involved. |
| `results[].neutral_citation` | The official neutral citation assigned to the judgment, such as '2026 FC 30'. |
| `results[].decision_date` | The date the judgment was issued, formatted as YYYY-MM-DD. |
| `results[].snippet` | An excerpt from the decision text highlighting the context around matching search terms. |
| `results[].url` | The web URL to the decision's overview page. |
| `results[].pdf_url` | The direct URL to download the decision as a PDF document. |

### Notes

- Dates passed to date_from and date_to must follow the YYYY-MM-DD format.
- Search results are paginated at 25 items per page; increment the page parameter to iterate through all hits up to total.
- To retrieve the complete text of a specific case returned in results, supply the item_id to [decisions-fct-cf-gc-ca/get-decision](get-decision.md).
- To find a case by an exact citation or docket number rather than searching text, use [decisions-fct-cf-gc-ca/resolve-citation](resolve-citation.md).
- Data comes from Federal Court of Canada Decisions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-fct-cf-gc-ca/search-decisions.json`](../../../catalog/models/decisions-fct-cf-gc-ca/search-decisions.json) · Store page: https://www.sandbase.ai/model/decisions-fct-cf-gc-ca/search-decisions
