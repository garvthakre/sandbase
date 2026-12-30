# Federal Court of Appeal Decisions Resolve Citation API: pricing, parameters and code examples

`decisions-fca-caf-gc-ca/resolve-citation` · data API · Federal Court of Appeal Decisions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-court-of-appeal-decisions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-fca-caf-gc-ca%2Fresolve-citation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a citation or docket number found in another document into the decision's item id, then read it with get_decision.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-fca-caf-gc-ca%2Fresolve-citation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-fca-caf-gc-ca%2Fresolve-citation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-fca-caf-gc-ca/resolve-citation", "citation": "2025 FCA 232"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-fca-caf-gc-ca/resolve-citation', {'citation': '2025 FCA 232'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-fca-caf-gc-ca/resolve-citation", {
  "citation": "2025 FCA 232"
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
	result, err := c.Run(ctx, "decisions-fca-caf-gc-ca/resolve-citation", sandbase.Params{
		"citation": "2025 FCA 232",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-fca-caf-gc-ca/resolve-citation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `citation` | string | yes | Neutral citation ('2025 FCA 232' or '2025 CAF 232') or docket number ('A-240-25').  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Most decisions are published in both official languages, some first in one; each result links to the version that exists.  |

## Details

This API resolves Federal Court of Appeal decisions by looking up an official neutral citation or court docket number. It requires a citation string, such as '2025 FCA 232' or 'A-240-25', and optionally accepts a language code ('en' or 'fr'). The endpoint returns matching case metadata, including the decision date, title, direct document links, and internal item identifier.

### Use cases

- Convert neutral citations extracted from legal texts into decision item identifiers.
- Retrieve direct PDF download URLs for decisions associated with a specific docket number.
- Verify whether a citation exists in the court record in English or French.
- Find the item ID required to fetch complete judgment text using decisions-fca-caf-gc-ca/get-decision.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-fca-caf-gc-ca/resolve-citation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"citation": "2025 FCA 232"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `citation` | string | Yes | Neutral citation ('2025 FCA 232' or '2025 CAF 232') or docket number ('A-240-25'). |
| `language` | string | No | Page language: 'en' (default) or 'fr'. Most decisions are published in both official languages, some first in one; each result links to the version that exists. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "citation": "2025 FCA 232",
  "count": 1,
  "language": "en",
  "matches": [
    {
      "decision_date": "2025-12-22",
      "item_id": 521747,
      "language": "en",
      "neutral_citation": "2025 FCA 232",
      "pdf_url": "https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/521747/1/document.do",
      "snippet": null,
      "title": "Canada (National Revenue) v. Shopify Inc.",
      "url": "https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/item/521747/index.do"
    }
  ],
  "observed_at_ms": 1798473660992,
  "source_url": "https://decisions.fca-caf.gc.ca/fca-caf/en/d/s/index.do?cont=&ref=2025+FCA+232&d1=&d2=&p=&col=53&su=&or="
}
```

### Response fields

| Field | Meaning |
|---|---|
| `citation` | The queried citation or docket string submitted in the request. |
| `count` | The total number of matching decision records returned. |
| `matches[].item_id` | Unique integer identifier for the court decision record. |
| `matches[].decision_date` | Date the decision was issued, in YYYY-MM-DD format. |
| `matches[].title` | Style of cause or case name for the decision. |
| `matches[].neutral_citation` | Official court neutral citation assigned to the case. |
| `matches[].pdf_url` | Direct URL to download the decision as a PDF document. |
| `matches[].url` | Web URL to the decision landing page on the court repository. |
| `observed_at_ms` | Unix timestamp in milliseconds when the query was executed against the repository. |

### Notes

- Accepts English neutral citations (e.g., '2025 FCA 232'), French neutral citations (e.g., '2025 CAF 232'), or court docket numbers (e.g., 'A-240-25').
- A neutral citation query returns an exact single match, whereas a docket number can return multiple decisions.
- Use the returned `item_id` with [decisions-fca-caf-gc-ca/get-decision](get-decision.md) to fetch the full decision content.
- Data comes from Federal Court of Appeal Decisions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-fca-caf-gc-ca/resolve-citation.json`](../../../catalog/models/decisions-fca-caf-gc-ca/resolve-citation.json) · Store page: https://www.sandbase.ai/model/decisions-fca-caf-gc-ca/resolve-citation
