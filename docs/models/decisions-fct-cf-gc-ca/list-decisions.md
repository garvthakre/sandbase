# Federal Court of Canada Decisions List Decisions API: pricing, parameters and code examples

`decisions-fct-cf-gc-ca/list-decisions` · data API · Federal Court of Canada Decisions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-court-of-canada-decisions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-fct-cf-gc-ca%2Flist-decisions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

See what the Federal Court decided in a given year or browse the latest decisions (pass the current year).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-fct-cf-gc-ca%2Flist-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-fct-cf-gc-ca%2Flist-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-fct-cf-gc-ca/list-decisions", "year": 1972}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-fct-cf-gc-ca/list-decisions', {'year': 1972})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-fct-cf-gc-ca/list-decisions", {
  "year": 1972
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
	result, err := c.Run(ctx, "decisions-fct-cf-gc-ca/list-decisions", sandbase.Params{
		"year": 1972,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-fct-cf-gc-ca/list-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 25 per page (default 1); the next page number is the continuation cursor.  |
| `year` | number | yes | Decision year, e.g. 2026.  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Recent decisions often exist only in English until the Court posts the French version.  |

## Details

This API retrieves Federal Court of Canada decisions released in a specified calendar year, ordered newest first with 25 items per page. Requests accept a target year, page number, and language preference to return decision metadata, official citations, and document URLs.

### Use cases

- Monitor newly released Federal Court decisions for the current year.
- Build an archive of Federal Court rulings starting from 1972.
- Extract report and neutral citations along with direct PDF download links.
- Track publication updates and French translation additions by calendar year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-fct-cf-gc-ca/list-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 1972}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Page language: 'en' (default) or 'fr'. Recent decisions often exist only in English until the Court posts the French version. |
| `page` | number | No | Result page, 25 per page (default 1); the next page number is the continuation cursor. |
| `year` | number | Yes | Decision year, e.g. 2026. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "language": "en",
  "observed_at_ms": 1798441497900,
  "page": 1,
  "results": [
    {
      "decision_date": "1972-05-02",
      "document_language": "en",
      "item_id": 366045,
      "neutral_citation": null,
      "pdf_url": "https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/366045/1/document.do",
      "report_citation": "[1972] 1 F.C. 585",
      "snippet": null,
      "title": "Stein v. Kathy K (Ship)",
      "url": "https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/item/366045/index.do"
    }
  ],
  "source_url": "https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/1972/nav_date.do",
  "total": 1,
  "year": 1972
}
```

### Response fields

| Field | Meaning |
|---|---|
| `year` | The calendar year of the decisions returned in the response. |
| `page` | The current page number of results, starting at 1. |
| `total` | The total number of decisions recorded for the specified year. |
| `results[].item_id` | The numeric unique identifier assigned to the court decision. |
| `results[].title` | The style of cause or case name of the decision. |
| `results[].decision_date` | The date the decision was issued, in YYYY-MM-DD format. |
| `results[].neutral_citation` | The official neutral citation for the case, or null if unassigned. |
| `results[].report_citation` | The printed law report citation for the case, or null if none. |
| `results[].url` | The direct URL to the decision's overview page on the court portal. |
| `results[].pdf_url` | The direct link to download the full-text PDF document. |

### Notes

- Results are paginated at 25 items per page; increment the `page` parameter to fetch subsequent records.
- Coverage begins in 1972 with complete yearly records available from 2001 onward.
- The `language` parameter defaults to 'en'; French versions may not be available immediately upon initial release.
- To retrieve the full text or metadata for a single ruling discovered in the list, pass the `item_id` to [decisions-fct-cf-gc-ca/get-decision](get-decision.md).
- Data comes from Federal Court of Canada Decisions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-fct-cf-gc-ca/list-decisions.json`](../../../catalog/models/decisions-fct-cf-gc-ca/list-decisions.json) · Store page: https://www.sandbase.ai/model/decisions-fct-cf-gc-ca/list-decisions
