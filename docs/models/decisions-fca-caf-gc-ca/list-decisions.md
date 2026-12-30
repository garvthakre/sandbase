# Federal Court of Appeal Decisions List Decisions API: pricing, parameters and code examples

`decisions-fca-caf-gc-ca/list-decisions` · data API · Federal Court of Appeal Decisions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-court-of-appeal-decisions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-fca-caf-gc-ca%2Flist-decisions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse what the Court decided in a year, or poll the current year for new decisions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-fca-caf-gc-ca%2Flist-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-fca-caf-gc-ca%2Flist-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-fca-caf-gc-ca/list-decisions", "year": 1988}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-fca-caf-gc-ca/list-decisions', {'year': 1988})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-fca-caf-gc-ca/list-decisions", {
  "year": 1988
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
	result, err := c.Run(ctx, "decisions-fca-caf-gc-ca/list-decisions", sandbase.Params{
		"year": 1988,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-fca-caf-gc-ca/list-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 25 per page (default 1).  |
| `year` | number | yes | Decision year (the collection starts in 1988 and is fullest from 1999).  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Most decisions are published in both official languages, some first in one; each result links to the version that exists.  |

## Details

This endpoint returns a list of Federal Court of Appeal decisions rendered in a specified calendar year, ordered from newest to oldest. It requires a decision year and supports optional pagination and language filtering. Each result provides core case metadata, including the decision date, case title, item ID, and direct links to the web and PDF versions.

### Use cases

- Polling the current calendar year to monitor and index newly released appellate court decisions.
- Backfilling an internal legal database with decisions from a specific year starting from 1988.
- Collecting document URLs and PDF links to automate case law download workflows.
- Gathering decision item IDs to retrieve full case texts using downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-fca-caf-gc-ca/list-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 1988}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Page language: 'en' (default) or 'fr'. Most decisions are published in both official languages, some first in one; each result links to the version that exists. |
| `page` | number | No | Result page, 25 per page (default 1). |
| `year` | number | Yes | Decision year (the collection starts in 1988 and is fullest from 1999). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "language": "en",
  "observed_at_ms": 1798473663940,
  "page": 1,
  "results": [
    {
      "decision_date": "1988-06-21",
      "item_id": 35796,
      "language": "en",
      "neutral_citation": null,
      "pdf_url": "https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/35796/1/document.do",
      "snippet": null,
      "title": "Toth v. Canada (Citizenship and Immigration)",
      "url": "https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/item/35796/index.do"
    }
  ],
  "source_url": "https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/1988/nav_date.do",
  "total": 1,
  "year": 1988
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of decisions published in the specified year. |
| `page` | Current page number of the paginated result set. |
| `results[].item_id` | Unique integer identifier for the decision record. |
| `results[].title` | Style of cause or case title for the decision. |
| `results[].decision_date` | Date the court rendered the decision, formatted as YYYY-MM-DD. |
| `results[].neutral_citation` | Official neutral citation string for the case, or null if unassigned. |
| `results[].url` | Web page URL linking to the decision record. |
| `results[].pdf_url` | Direct download link for the PDF version of the judgment. |

### Notes

- Results are paginated at 25 items per page and ordered with the newest decisions first.
- Data coverage begins in 1988, with the most complete records available from 1999 onward.
- The `language` parameter accepts 'en' or 'fr', returning links to the language edition available.
- To retrieve the full content of an item, pass its `item_id` to [decisions-fca-caf-gc-ca/get-decision](get-decision.md).
- Data comes from Federal Court of Appeal Decisions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-fca-caf-gc-ca/list-decisions.json`](../../../catalog/models/decisions-fca-caf-gc-ca/list-decisions.json) · Store page: https://www.sandbase.ai/model/decisions-fca-caf-gc-ca/list-decisions
