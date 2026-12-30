# Federal Court of Canada Decisions Get Decision API: pricing, parameters and code examples

`decisions-fct-cf-gc-ca/get-decision` · data API · Federal Court of Canada Decisions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-court-of-canada-decisions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=decisions-fct-cf-gc-ca%2Fget-decision#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read what the Court held and why, quote a paragraph, or get a decision's citation, file numbers and judge.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=decisions-fct-cf-gc-ca%2Fget-decision#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=decisions-fct-cf-gc-ca%2Fget-decision#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "decisions-fct-cf-gc-ca/get-decision", "item_id": 531684}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('decisions-fct-cf-gc-ca/get-decision', {'item_id': 531684})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("decisions-fct-cf-gc-ca/get-decision", {
  "item_id": 531684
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
	result, err := c.Run(ctx, "decisions-fct-cf-gc-ca/get-decision", sandbase.Params{
		"item_id": 531684,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/decisions-fct-cf-gc-ca/get-decision` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A decision URL instead of item_id, e.g. https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/item/531684/index.do (decisions.fct-cf.ca links work too). Its language is used unless language is set.  |
| `offset` | number |  | Character offset into the decision text (default 0); use the continuation cursor.  |
| `item_id` | number |  | Decisia item id, from the other functions or a decision URL (/item/531684/).  |
| `language` | string |  | Page language: 'en' (default) or 'fr'. When the French version does not exist yet the English one is returned with a warning.  |
| `max_chars` | number |  | Most characters of text to return (default 30000).  |

## Details

This API retrieves the metadata, official citations, downloadable PDF links, and full text for a single Federal Court of Canada decision. Requests require either an item ID or a court decision URL, along with optional parameters to handle language and text chunk pagination.

### Use cases

- Retrieve full-text reasons and judgments for legal research and case analysis.
- Extract official neutral citations and court docket numbers to index case law records.
- Access direct links to official PDF copies of court judgments for document archiving.
- Page through long decision texts in character-bounded chunks to extract specific paragraphs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/decisions-fct-cf-gc-ca/get-decision" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_id": 531684}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | number | No | Decisia item id, from the other functions or a decision URL (/item/531684/). |
| `language` | string | No | Page language: 'en' (default) or 'fr'. When the French version does not exist yet the English one is returned with a warning. |
| `max_chars` | number | No | Most characters of text to return (default 30000). |
| `offset` | number | No | Character offset into the decision text (default 0); use the continuation cursor. |
| `url` | string | No | A decision URL instead of item_id, e.g. https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/item/531684/index.do (decisions.fct-cf.ca links work too). Its language is used unless language is set. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collection": "Federal Court Decisions",
  "decision_date": "2026-10-23",
  "file_numbers": [
    "IMM-10290-25"
  ],
  "item_id": 531684,
  "language": "en",
  "neutral_citation": "2026 FC 1296",
  "notes": null,
  "observed_at_ms": 1798442842813,
  "pdf_url": "https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/531684/1/document.do",
  "report_citation": null,
  "reported_version_url": null,
  "source_url": "https://decisions.fct-cf.gc.ca/fc-cf/decisions/en/item/531684/index.do",
  "text": "Date: 20261023\nDocket: IMM-10290-25\nCitation: 2026 FC 1296\nToronto, Ontario, October 23, 2026\nPRESENT: The Honourable Justice Thorne\nBETWEEN:\nDANIEL MIHRETEA...",
  "text_offset": 0,
  "text_total_chars": 6803,
  "title": "Kidane v. Canada (Citizenship and Immigration)"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `decision_date` | The date the decision was rendered, formatted as YYYY-MM-DD. |
| `file_numbers[]` | Court docket or file number assigned to the proceeding. |
| `item_id` | The unique numerical identifier for the decision record in the court database. |
| `neutral_citation` | The official neutral citation assigned to the decision by the court. |
| `pdf_url` | Direct URL to the official downloadable PDF version of the decision. |
| `title` | The style of cause or case title identifying the parties involved. |
| `text` | The plain text content of the decision starting at the requested character offset. |
| `text_offset` | The starting character index of the returned text chunk relative to the full document. |
| `text_total_chars` | The total length of the decision's full text in characters. |

### Notes

- You can identify decisions using an `item_id` obtained from [decisions-fct-cf-gc-ca/search-decisions](search-decisions.md) or [decisions-fct-cf-gc-ca/resolve-citation](resolve-citation.md), or by providing a full `url` string.
- Decisions longer than `max_chars` (default 30,000) require pagination by passing the subsequent character index into `offset` until reaching `text_total_chars`.
- The `language` parameter defaults to `en`; if `fr` is requested but no French translation has been published yet, the English version is returned.
- Data comes from Federal Court of Canada Decisions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/decisions-fct-cf-gc-ca/get-decision.json`](../../../catalog/models/decisions-fct-cf-gc-ca/get-decision.json) · Store page: https://www.sandbase.ai/model/decisions-fct-cf-gc-ca/get-decision
