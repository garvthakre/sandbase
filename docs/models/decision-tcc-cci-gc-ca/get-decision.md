# Tax Court of Canada Judgments Decision Details API: pricing, parameters and code examples

`decision-tcc-cci-gc-ca/get-decision` · data API · Tax Court of Canada Judgments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tax-court-of-canada-judgments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decision-tcc-cci-gc-ca%2Fget-decision#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read what the Court held and why, quote a paragraph, or get a judgment's file numbers, judge and procedure.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decision-tcc-cci-gc-ca%2Fget-decision#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decision-tcc-cci-gc-ca%2Fget-decision#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decision-tcc-cci-gc-ca/get-decision", "item_id": 521715}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decision-tcc-cci-gc-ca/get-decision', {'item_id': 521715})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decision-tcc-cci-gc-ca/get-decision", {
  "item_id": 521715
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
	result, err := c.Run(ctx, "decision-tcc-cci-gc-ca/get-decision", sandbase.Params{
		"item_id": 521715,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decision-tcc-cci-gc-ca/get-decision` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A decision page or PDF URL instead of item_id, e.g. https://decision.tcc-cci.gc.ca/tcc-cci/decisions/en/item/521718/index.do (decision.tcc-cci.ca links work too); its language is used when language is not given.  |
| `offset` | number |  | Character offset into the text (default 0); use the continuation cursor.  |
| `item_id` | number |  | Decisia item id, from the other functions or a decision URL (/item/521718/).  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. Many judgments are published in both official languages; some only in the language of the hearing.  |
| `max_chars` | number |  | Most characters of text to return (default 30000).  |

## Details

This API returns the metadata and full text of a single Tax Court of Canada judgment. It accepts either an item identifier or a decision web/PDF URL as input. The response provides structured case metadata along with plain text reasons that can be retrieved in character-delimited slices.

### Use cases

- Extract the full ruling and reasoning text of a tax court decision for legal analysis.
- Retrieve presiding judges, docket numbers, and neutral citations for a specific case.
- Access direct download links for the official court PDF document.
- Verify the statutory subjects and legal procedure applied to an appeal.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decision-tcc-cci-gc-ca/get-decision" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_id": 521715}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | number | No | Decisia item id, from the other functions or a decision URL (/item/521718/). |
| `language` | string | No | Page language: 'en' (default) or 'fr'. Many judgments are published in both official languages; some only in the language of the hearing. |
| `max_chars` | number | No | Most characters of text to return (default 30000). |
| `offset` | number | No | Character offset into the text (default 0); use the continuation cursor. |
| `url` | string | No | A decision page or PDF URL instead of item_id, e.g. https://decision.tcc-cci.gc.ca/tcc-cci/decisions/en/item/521718/index.do (decision.tcc-cci.ca links work too); its language is used when language is not given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collection": "Tax Court of Canada Judgments",
  "decision_date": "2026-10-16",
  "file_numbers": [
    "2025-1491(EI)"
  ],
  "item_id": 521715,
  "judges": [
    "Lara Friedlander"
  ],
  "language": "en",
  "neutral_citation": "2026 TCC 179",
  "observed_at_ms": 1798476936579,
  "pdf_url": "https://decision.tcc-cci.gc.ca/tcc-cci/decisions/en/521715/1/document.do",
  "procedure": null,
  "source_url": "https://decision.tcc-cci.gc.ca/tcc-cci/decisions/en/item/521715/index.do",
  "subjects": [
    "Employment Insurance Act"
  ],
  "text": "Docket: 2025-1491(EI)\nBETWEEN:\nHARSHITA HARSHITA,\nAppellant,\nand\nTHE MINISTER OF NATIONAL REVENUE,\nRespondent,\nand\nLES PRODUCTIONS BEAUTY WORLD SEARCH INC.,\n...",
  "text_offset": 0,
  "text_total_chars": 49906,
  "title": "Harshita v. M.N.R."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The style of cause or case title representing the parties involved. |
| `decision_date` | The date the decision was issued, formatted as YYYY-MM-DD. |
| `neutral_citation` | The official neutral citation assigned by the court. |
| `file_numbers[]` | Court docket number assigned to the proceeding. |
| `judges[]` | Name of the presiding judge on the matter. |
| `pdf_url` | Direct link to the official court PDF version of the document. |
| `text` | The plain text segment of the judgment reasons starting from the requested offset. |
| `text_offset` | The zero-based character index indicating where the returned text chunk starts. |
| `text_total_chars` | Total character count of the entire judgment text. |

### Notes

- You can discover an item ID using [decision-tcc-cci-gc-ca/search-decisions](search-decisions.md) or by resolving a citation with [decision-tcc-cci-gc-ca/resolve-citation](resolve-citation.md).
- Long decisions are paginated across calls by setting `offset` to retrieve subsequent sections up to `text_total_chars`, using `max_chars` to control segment length (default is 30,000 characters).
- Either `item_id` or `url` must be supplied; if passing `url`, the page language is inferred from the link unless `language` is explicitly provided.
- Data comes from Tax Court of Canada Judgments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decision-tcc-cci-gc-ca/get-decision.json`](../../../catalog/models/decision-tcc-cci-gc-ca/get-decision.json) · Store page: https://www.sandbase.ai/model/decision-tcc-cci-gc-ca/get-decision
