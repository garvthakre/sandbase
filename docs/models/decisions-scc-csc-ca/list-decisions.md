# Supreme Court of Canada Judgments List Decisions API: pricing, parameters and code examples

`decisions-scc-csc-ca/list-decisions` · data API · Supreme Court of Canada Judgments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/supreme-court-of-canada-judgments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-scc-csc-ca%2Flist-decisions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse what the Court decided in a year, or poll the current year for new judgments.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-scc-csc-ca%2Flist-decisions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-scc-csc-ca%2Flist-decisions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-scc-csc-ca/list-decisions", "year": 1876}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-scc-csc-ca/list-decisions', {'year': 1876})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-scc-csc-ca/list-decisions", {
  "year": 1876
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
	result, err := c.Run(ctx, "decisions-scc-csc-ca/list-decisions", sandbase.Params{
		"year": 1876,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-scc-csc-ca/list-decisions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 25 per page (default 1).  |
| `year` | number | yes | Judgment year (the collection starts in 1876).  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Every judgment is published in both official languages.  |

## Details

This API lists Supreme Court of Canada judgments rendered in a given calendar year, ordered from newest to oldest. It requires a target judgment year, with optional parameters to select the page number and language ('en' or 'fr'). Each response includes pagination details, the year's total judgment count, and an array of decision summaries.

### Use cases

- Compile a complete registry of Supreme Court of Canada decisions issued during a specific year.
- Poll page one for the current year to detect newly released decisions as they are published.
- Extract decision identifiers and publication dates to feed downstream legal research pipelines.
- Retrieve French-language listings and metadata for bilingual case tracking systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-scc-csc-ca/list-decisions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 1876}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Page language: 'en' (default) or 'fr'. Every judgment is published in both official languages. |
| `page` | number | No | Result page, 25 per page (default 1). |
| `year` | number | Yes | Judgment year (the collection starts in 1876). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "language": "en",
  "observed_at_ms": 1798441719753,
  "page": 1,
  "results": [],
  "source_url": "https://decisions.scc-csc.ca/scc-csc/scc-csc/en/1876/nav_date.do",
  "total": 0,
  "year": 1876
}
```

### Response fields

| Field | Meaning |
|---|---|
| `language` | The language code of the results, either 'en' or 'fr'. |
| `observed_at_ms` | Unix timestamp in milliseconds when the data was retrieved. |
| `page` | The current page number of the results. |
| `results` | A list of judgment summary records for the requested year and page. |
| `source_url` | The direct URL to the source listing page on decisions.scc-csc.ca. |
| `total` | The total number of judgments recorded for the specified year. |
| `year` | The calendar year associated with the returned decisions. |

### Notes

- Results are returned in batches of 25 items per page, starting at page 1.
- The judgment archive begins in 1876; years with no recorded judgments return an empty `results` array and a `total` of 0.
- Individual decision details can be fetched using [decisions-scc-csc-ca/get-decision](get-decision.md).
- To look up judgments by topic or keyword rather than calendar year, use [decisions-scc-csc-ca/search-decisions](search-decisions.md).
- Data comes from Supreme Court of Canada Judgments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-scc-csc-ca/list-decisions.json`](../../../catalog/models/decisions-scc-csc-ca/list-decisions.json) · Store page: https://www.sandbase.ai/model/decisions-scc-csc-ca/list-decisions
