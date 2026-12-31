# Tax Court of Canada Judgments Citation Resolution API: pricing, parameters and code examples

`decision-tcc-cci-gc-ca/resolve-citation` · data API · Tax Court of Canada Judgments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tax-court-of-canada-judgments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decision-tcc-cci-gc-ca%2Fresolve-citation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a citation or docket number found in a notice of appeal, article or another judgment into the decision record, then read it with get_decision.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decision-tcc-cci-gc-ca%2Fresolve-citation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decision-tcc-cci-gc-ca%2Fresolve-citation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decision-tcc-cci-gc-ca/resolve-citation", "citation": "2026 TCC 179"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decision-tcc-cci-gc-ca/resolve-citation', {'citation': '2026 TCC 179'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decision-tcc-cci-gc-ca/resolve-citation", {
  "citation": "2026 TCC 179"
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
	result, err := c.Run(ctx, "decision-tcc-cci-gc-ca/resolve-citation", sandbase.Params{
		"citation": "2026 TCC 179",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decision-tcc-cci-gc-ca/resolve-citation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `citation` | string | yes | Neutral citation ('2026 TCC 179' or '2026 CCI 179') or file number ('2025-1491(EI)', '95-4067(IT)I').  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Many judgments are published in both official languages; some only in the language of the hearing.  |

## Details

This API resolves a Tax Court of Canada neutral citation or court file number into judgment metadata and document identifiers. It requires a citation or file number string and accepts an optional language parameter to select English or French records.

### Use cases

- Look up the internal item ID for a citation found in a legal brief to fetch full judgment details via get-decision.
- Retrieve official PDF and web URLs for a Tax Court of Canada judgment using its neutral citation.
- Map an older court docket or file number to its corresponding published decision record.
- Check whether a cited tax ruling exists in English or French.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decision-tcc-cci-gc-ca/resolve-citation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"citation": "2026 TCC 179"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `citation` | string | Yes | Neutral citation ('2026 TCC 179' or '2026 CCI 179') or file number ('2025-1491(EI)', '95-4067(IT)I'). |
| `language` | string | No | Page language: 'en' (default) or 'fr'. Many judgments are published in both official languages; some only in the language of the hearing. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "citation": "2026 TCC 179",
  "count": 1,
  "language": "en",
  "matches": [
    {
      "decision_date": "2026-10-16",
      "item_id": 521715,
      "language": "en",
      "neutral_citation": "2026 TCC 179",
      "pdf_url": "https://decision.tcc-cci.gc.ca/tcc-cci/decisions/en/521715/1/document.do",
      "subjects": [
        "Employment Insurance Act"
      ],
      "title": "Harshita v. M.N.R.",
      "url": "https://decision.tcc-cci.gc.ca/tcc-cci/decisions/en/item/521715/index.do"
    }
  ],
  "observed_at_ms": 1798473717187,
  "source_url": "https://decision.tcc-cci.gc.ca/tcc-cci/en/d/s/index.do?cont=&ref=2026+TCC+179&d1=&d2=&p=&col=52&su=&or="
}
```

### Response fields

| Field | Meaning |
|---|---|
| `citation` | The queried neutral citation or court file number string. |
| `count` | The number of matching judgment records returned. |
| `language` | The requested or resolved language code ('en' or 'fr'). |
| `matches[].item_id` | The integer identifier for the judgment, used to retrieve full decision details. |
| `matches[].neutral_citation` | The official neutral citation assigned to the judgment, such as '2026 TCC 179'. |
| `matches[].decision_date` | The date the decision was issued, formatted as YYYY-MM-DD. |
| `matches[].title` | The style of cause or case title for the judgment. |
| `matches[].pdf_url` | The direct URL to download the judgment in PDF format. |
| `matches[].subjects[]` | Statutory acts or legal subject areas associated with the case. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the query result was captured. |

### Notes

- Accepts English neutral citations (e.g., '2026 TCC 179'), French neutral citations (e.g., '2026 CCI 179'), and file numbers (e.g., '2025-1491(EI)').
- Use the extracted `matches[].item_id` with [decision-tcc-cci-gc-ca/get-decision](get-decision.md) to fetch the full decision text.
- Citations that do not correspond to an existing record return an empty matches list with count 0.
- Data comes from Tax Court of Canada Judgments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decision-tcc-cci-gc-ca/resolve-citation.json`](../../../catalog/models/decision-tcc-cci-gc-ca/resolve-citation.json) · Store page: https://www.sandbase.ai/model/decision-tcc-cci-gc-ca/resolve-citation
