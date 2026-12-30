# Federal Court of Appeal Decisions Get Decision API: pricing, parameters and code examples

`decisions-fca-caf-gc-ca/get-decision` · data API · Federal Court of Appeal Decisions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-court-of-appeal-decisions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-fca-caf-gc-ca%2Fget-decision#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a decision found with search_decisions, list_decisions or resolve_citation, or from a pasted decisions.fca-caf.gc.ca URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-fca-caf-gc-ca%2Fget-decision#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-fca-caf-gc-ca%2Fget-decision#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-fca-caf-gc-ca/get-decision", "item_id": 521747}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-fca-caf-gc-ca/get-decision', {'item_id': 521747})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-fca-caf-gc-ca/get-decision", {
  "item_id": 521747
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
	result, err := c.Run(ctx, "decisions-fca-caf-gc-ca/get-decision", sandbase.Params{
		"item_id": 521747,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-fca-caf-gc-ca/get-decision` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Decision URL, e.g. https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/item/521747/index.do; its language is used unless language is given.  |
| `offset` | number |  | Character offset into the text (default 0); the continuation cursor is the next offset.  |
| `item_id` | number |  | Decisia item id from another function.  |
| `language` | string |  | Version to read: 'en' (default) or 'fr'. When that version is not published the other one is returned with a language_unavailable warning.  |
| `max_chars` | number |  | Most characters of text to return (default 30000).  |

## Details

This endpoint retrieves the complete record of a single Federal Court of Appeal decision, including style of cause, neutral citation, file numbers, PDF links, and judgment text. It requires either a Decisia numeric item ID or a full decision URL, with optional parameters to control language and text pagination.

### Use cases

- Fetching full judicial reasons and counsel lists after discovering a case through search.
- Resolving docket numbers and neutral citations to official PDF documents.
- Streaming or chunking long legal opinions using character offsets for automated analysis.
- Extracting structured decision dates and titles for legal research databases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-fca-caf-gc-ca/get-decision" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_id": 521747}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | number | No | Decisia item id from another function. |
| `language` | string | No | Version to read: 'en' (default) or 'fr'. When that version is not published the other one is returned with a language_unavailable warning. |
| `max_chars` | number | No | Most characters of text to return (default 30000). |
| `offset` | number | No | Character offset into the text (default 0); the continuation cursor is the next offset. |
| `url` | string | No | Decision URL, e.g. https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/item/521747/index.do; its language is used unless language is given. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collection": "Federal Court of Appeal Decisions",
  "decision_date": "2025-12-22",
  "file_numbers": [
    "A-240-25"
  ],
  "item_id": 521747,
  "language": "en",
  "neutral_citation": "2025 FCA 232",
  "observed_at_ms": 1798476831351,
  "pdf_url": "https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/521747/1/document.do",
  "report_links": [],
  "source_url": "https://decisions.fca-caf.gc.ca/fca-caf/decisions/en/item/521747/index.do",
  "text": "Date: 20251222\nDocket: A-240-25\nCitation: 2025 FCA 232\nPresent: GOYETTE J.A.\nBETWEEN:\nMINISTER OF NATIONAL REVENUE\nAppellant\nand\nSHOPIFY INC.\nRespondent\nDeal...",
  "text_offset": 0,
  "text_total_chars": 18553,
  "title": "Canada (National Revenue) v. Shopify Inc."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The style of cause or formal title of the case. |
| `decision_date` | The date the court issued the decision, formatted as YYYY-MM-DD. |
| `neutral_citation` | The official neutral citation assigned to the decision. |
| `file_numbers[]` | Appellate court file or docket number associated with the proceeding. |
| `pdf_url` | Direct URL to the official PDF file of the decision document. |
| `text` | Plaintext extract of the document segment, containing the cover page, reasons, and appearances. |
| `text_offset` | Zero-based character index indicating where the returned text begins. |
| `text_total_chars` | Total character count of the full decision text. |
| `language` | The language code of the returned document, either 'en' or 'fr'. |

### Notes

- Specify the target decision using either an `item_id` or a valid `url` from decisions.fca-caf.gc.ca.
- Decisions can be paginated by passing `offset` and `max_chars` (default limit is 30,000 characters).
- If the requested `language` is not published, the alternative available language is returned instead.
- Decision identifiers and URLs can be retrieved using [decisions-fca-caf-gc-ca/search-decisions](search-decisions.md) or [decisions-fca-caf-gc-ca/resolve-citation](resolve-citation.md).
- Data comes from Federal Court of Appeal Decisions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-fca-caf-gc-ca/get-decision.json`](../../../catalog/models/decisions-fca-caf-gc-ca/get-decision.json) · Store page: https://www.sandbase.ai/model/decisions-fca-caf-gc-ca/get-decision
