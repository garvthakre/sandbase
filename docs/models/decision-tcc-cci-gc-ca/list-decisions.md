# Tax Court of Canada Judgments List Decisions API: pricing, parameters and code examples

`decision-tcc-cci-gc-ca/list-decisions` · data API · Tax Court of Canada Judgments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tax-court-of-canada-judgments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decision-tcc-cci-gc-ca%2Flist-decisions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse what the Tax Court of Canada decided in a given year, or watch for new judgments (the current year lists the latest first).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decision-tcc-cci-gc-ca%2Flist-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decision-tcc-cci-gc-ca%2Flist-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decision-tcc-cci-gc-ca/list-decisions", "year": 1996}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decision-tcc-cci-gc-ca/list-decisions', {'year': 1996})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decision-tcc-cci-gc-ca/list-decisions", {
  "year": 1996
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
	result, err := c.Run(ctx, "decision-tcc-cci-gc-ca/list-decisions", sandbase.Params{
		"year": 1996,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decision-tcc-cci-gc-ca/list-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 25 per page (default 1); the next page number is the continuation cursor.  |
| `year` | number | yes | Judgment year, 1996 or later.  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Many judgments are published in both official languages; some only in the language of the hearing.  |

## Details

This API lists Tax Court of Canada judgments released in a specific calendar year from 1996 onward. It requires a judgment year and supports optional parameters for language and pagination. Each record includes decision metadata such as the case title, release date, internal item ID, relevant statutes, and source URLs.

### Use cases

- Track newly released Tax Court of Canada rulings throughout the current calendar year.
- Compile an archive of all tax disputes decided under a specific year.
- Extract judgment item IDs to fetch full-text decisions via downstream endpoints.
- Identify cases associated with specific statutes such as the Income Tax Act or Excise Tax Act.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decision-tcc-cci-gc-ca/list-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 1996}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Page language: 'en' (default) or 'fr'. Many judgments are published in both official languages; some only in the language of the hearing. |
| `page` | number | No | Result page, 25 per page (default 1); the next page number is the continuation cursor. |
| `year` | number | Yes | Judgment year, 1996 or later. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "language": "en",
  "observed_at_ms": 1798473717155,
  "page": 1,
  "results": [
    {
      "decision_date": "1996-10-16",
      "item_id": 25281,
      "language": "en",
      "neutral_citation": null,
      "pdf_url": null,
      "subjects": [
        "Income Tax Act"
      ],
      "title": "Marshall v. The Queen",
      "url": "https://decision.tcc-cci.gc.ca/tcc-cci/decisions/en/item/25281/index.do"
    }
  ],
  "source_url": "https://decision.tcc-cci.gc.ca/tcc-cci/decisions/en/1996/nav_date.do",
  "total": 2,
  "year": 1996
}
```

### Response fields

| Field | Meaning |
|---|---|
| `year` | The four-digit calendar year for which decisions are listed. |
| `page` | The current page number of the paginated results. |
| `total` | The total number of judgments available for the selected year. |
| `results[].item_id` | The unique numerical identifier assigned to the decision by the court repository. |
| `results[].title` | The style of cause or case title, such as the names of the appellant and respondent. |
| `results[].decision_date` | The date the judgment was rendered, formatted as YYYY-MM-DD. |
| `results[].subjects[]` | A statute or legal topic category associated with the ruling, such as the Income Tax Act. |
| `results[].url` | The direct web link to the HTML judgment record on the court's website. |
| `results[].neutral_citation` | The official neutral citation assigned to the case, or null if unassigned. |

### Notes

- Results are paginated at 25 entries per page, with the `page` parameter functioning as the pagination cursor.
- The earliest available judgment `year` is 1996.
- To retrieve the full text of a specific judgment using its `item_id`, use [decision-tcc-cci-gc-ca/get-decision](get-decision.md).
- Data comes from Tax Court of Canada Judgments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decision-tcc-cci-gc-ca/list-decisions.json`](../../../catalog/models/decision-tcc-cci-gc-ca/list-decisions.json) · Store page: https://www.sandbase.ai/model/decision-tcc-cci-gc-ca/list-decisions
