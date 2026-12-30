# Federal Court of Appeal Decisions Search Decisions API: pricing, parameters and code examples

`decisions-fca-caf-gc-ca/search-decisions` · data API · Federal Court of Appeal Decisions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-court-of-appeal-decisions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-fca-caf-gc-ca%2Fsearch-decisions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Federal Court of Appeal cases on a legal topic ('procedural fairness', 'Income Tax Act section 231.2') or by party name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-fca-caf-gc-ca%2Fsearch-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-fca-caf-gc-ca%2Fsearch-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-fca-caf-gc-ca/search-decisions", "query": "procedural fairness"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-fca-caf-gc-ca/search-decisions', {'query': 'procedural fairness'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-fca-caf-gc-ca/search-decisions", {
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
	result, err := c.Run(ctx, "decisions-fca-caf-gc-ca/search-decisions", sandbase.Params{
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

Same call via the path form: `POST /v1/api/decisions-fca-caf-gc-ca/search-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 25 per page (default 1); the next page number is the continuation cursor.  |
| `sort` | string |  | 'relevance' (default) or 'date' (newest first).  |
| `query` | string | yes | Words to find in the decisions; the site's syntax applies (quotes for a phrase).  |
| `date_to` | string |  | Latest decision date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Most decisions are published in both official languages, some first in one; each result links to the version that exists.  |
| `date_from` | string |  | Earliest decision date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$.  |

## Details

This API performs full-text searches across Federal Court of Appeal decisions and returns matching records with citations, titles, decision dates, text snippets, and document URLs. It requires a text query and supports optional filters for date ranges, language, result sorting, and page number.

### Use cases

- Search for decisions discussing specific legal doctrines, such as procedural fairness or standard of review.
- Find past judgments involving a specific litigant or corporate party by name.
- Track appellate rulings published within a specific calendar year or date window.
- Locate decision IDs and neutral citations to build automated legal research workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-fca-caf-gc-ca/search-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date_from": "2020-01-01", "date_to": "2022-12-31", "query": "procedural fairness"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | No | Earliest decision date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `date_to` | string | No | Latest decision date, YYYY-MM-DD. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `language` | string | No | Page language: 'en' (default) or 'fr'. Most decisions are published in both official languages, some first in one; each result links to the version that exists. |
| `page` | number | No | Result page, 25 per page (default 1); the next page number is the continuation cursor. |
| `query` | string | Yes | Words to find in the decisions; the site's syntax applies (quotes for a phrase). |
| `sort` | string | No | 'relevance' (default) or 'date' (newest first). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date_from": "2020-01-01",
  "date_to": "2022-12-31",
  "language": "en",
  "observed_at_ms": 1798476838340,
  "page": 1,
  "query": "procedural fairness",
  "results": [
    {
      "decision_date": "2021-12-06",
      "item_id": 517345,
      "language": "en",
      "neutral_citation": "2021 FCA 236",
      "pdf_url": "https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/517345/1/document.do",
      "snippet": "[54] A court assessing a procedural fairness argument is required to ask whether the procedure was fair having regard to all of the circumstances, including ...",
      "title": "Denso Manufacturing Canada, Inc. v. Canada (National Revenue)",
      "url": "https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/item/517345/index.do"
    }
  ],
  "sort": "relevance",
  "source_url": "https://decisions.fca-caf.gc.ca/fca-caf/en/d/s/index.do?cont=procedural+fairness&ref=&d1=2020-01-01&d2=2022-12-31&p=&col=53&su=&or=",
  "total": 208
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of decisions matching the query and filter criteria. |
| `page` | Current page number of the search results. |
| `results[].item_id` | Unique integer identifier for the court decision. |
| `results[].title` | Style of cause representing the parties in the case. |
| `results[].neutral_citation` | Official neutral citation assigned to the decision, such as '2021 FCA 236'. |
| `results[].decision_date` | Date the decision was issued, formatted as YYYY-MM-DD. |
| `results[].snippet` | Extracted excerpt from the decision text highlighting matching search terms. |
| `results[].url` | Web page URL for the decision. |
| `results[].pdf_url` | Direct URL to download the decision as a PDF file. |

### Notes

- Dates must be formatted as YYYY-MM-DD for both date_from and date_to parameters.
- Results return up to 25 decisions per page; increment the page parameter to paginate through matches.
- To retrieve the complete text of a matching record, pass results[].item_id to [decisions-fca-caf-gc-ca/get-decision](get-decision.md).
- To look up a decision directly by citation or docket number rather than searching text, use [decisions-fca-caf-gc-ca/resolve-citation](resolve-citation.md).
- Data comes from Federal Court of Appeal Decisions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-fca-caf-gc-ca/search-decisions.json`](../../../catalog/models/decisions-fca-caf-gc-ca/search-decisions.json) · Store page: https://www.sandbase.ai/model/decisions-fca-caf-gc-ca/search-decisions
