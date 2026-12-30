# Cornell LII Get Cfr Section API: pricing, parameters and code examples

`law-cornell-edu/get-cfr-section` · data API · Cornell LII · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cornell-lii.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=law-cornell-edu%2Fget-cfr-section#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get CFR section body text in Markdown, headings, and metadata by providing a standard citation string, Cornell LII URL, or title and section number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=law-cornell-edu%2Fget-cfr-section#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=law-cornell-edu%2Fget-cfr-section#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "law-cornell-edu/get-cfr-section", "citation": "26 CFR 1.1502-13"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('law-cornell-edu/get-cfr-section', {'citation': '26 CFR 1.1502-13'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("law-cornell-edu/get-cfr-section", {
  "citation": "26 CFR 1.1502-13"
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
	result, err := c.Run(ctx, "law-cornell-edu/get-cfr-section", sandbase.Params{
		"citation": "26 CFR 1.1502-13",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/law-cornell-edu/get-cfr-section` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | LII section page URL, e.g. https://www.law.cornell.edu/cfr/text/26/1.1502-13.  |
| `title` | number |  | CFR title number; pass with section.  |
| `offset` | number |  | Character offset into the section text (default 0); pass the previous call's next_offset to continue.  |
| `section` | string |  | Section number as part.section, e.g. '1.1502-13' or '101.9'.  |
| `citation` | string |  | Citation such as '26 CFR 1.1502-13'.  |
| `max_chars` | number |  | Characters of Markdown text to return (default 50000). Long sections (some CFR sections exceed 250,000 characters) are paged with offset.  |

## Details

This API retrieves the text and structural metadata of a single Code of Federal Regulations (CFR) section. Requests accept either a standard citation string, a full LII URL, or a title number combined with a section number. The response includes the section heading, hierarchical breadcrumbs, publication source details, and the body text formatted as Markdown.

### Use cases

- Fetching federal tax regulations like 26 CFR 1.1502-13 for corporate tax compliance workflows.
- Retrieving FDA nutrition labeling requirements at 21 CFR 101.9 for food packaging verification.
- Parsing pasted law.cornell.edu/cfr/ URLs into structured regulatory text and metadata.
- Paging through long regulatory sections to ingest clean Markdown into legal document stores.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/law-cornell-edu/get-cfr-section" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"citation": "26 CFR 1.1502-13"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `citation` | string | No | Citation such as '26 CFR 1.1502-13'. |
| `max_chars` | number | No | Characters of Markdown text to return (default 50000). Long sections (some CFR sections exceed 250,000 characters) are paged with offset. |
| `offset` | number | No | Character offset into the section text (default 0); pass the previous call's next_offset to continue. |
| `section` | string | No | Section number as part.section, e.g. '1.1502-13' or '101.9'. |
| `title` | number | No | CFR title number; pass with section. |
| `url` | string | No | LII section page URL, e.g. https://www.law.cornell.edu/cfr/text/26/1.1502-13. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumbs": [
    {
      "name": "Electronic Code of Federal Regulations (e-CFR)",
      "url": "https://www.law.cornell.edu/cfr/text"
    }
  ],
  "chars": 268200,
  "citation": "26 CFR § 1.1502-13",
  "editorial_note": "For Federal Register citations affecting § 1.1502-13, see the List of CFR Sections Affected, which appears in the Finding Aids section of the printed volume ...",
  "heading": "Intercompany transactions.",
  "next": {
    "label": "Application of opportunity zone rules to members of a consolidated group.",
    "url": "https://www.law.cornell.edu/cfr/text/26/1.1502-14Z"
  },
  "next_offset": 50000,
  "notes": null,
  "observed_at_ms": 1798442464730,
  "offset": 0,
  "page_title": "26 CFR § 1.1502-13 - Intercompany transactions.",
  "previous": {
    "label": "Separate taxable income.",
    "url": "https://www.law.cornell.edu/cfr/text/26/1.1502-12"
  },
  "section": "1.1502-13",
  "source": "[T.D. 8597, 60 FR 36685, July 18, 1995]",
  "status": null,
  "text": "(a) *In general*—(1) *Purpose.* This section provides rules for taking into account items of income, gain, deduction, and loss of members from intercompany t...",
  "title_number": "26",
  "truncated": true,
  "url": "https://www.law.cornell.edu/cfr/text/26/1.1502-13"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `citation` | The formatted legal citation for the section, such as '26 CFR § 1.1502-13'. |
| `heading` | The official title or heading of the regulatory section. |
| `text` | The regulatory text returned for the requested segment, formatted as Markdown. |
| `chars` | Total character count of the complete section text. |
| `offset` | Character index where the returned text chunk begins. |
| `next_offset` | Character offset to provide in the next request when text is truncated, or null if complete. |
| `truncated` | Boolean indicating whether the returned text was truncated by max_chars. |
| `source` | Federal Register source and rule citation indicating when the rule was promulgated. |
| `breadcrumbs[].name` | Name of an enclosing regulatory hierarchy node, such as the title or chapter. |
| `next.url` | Web URL for the immediately following CFR section. |

### Notes

- Sections can be queried using a citation string (e.g., '26 CFR 1.1502-13'), an LII page URL, or both a title number and section string together.
- Text output defaults to 50,000 characters per call; if truncated is true, pass next_offset into the offset parameter on the next request to read subsequent content.
- For federal statutory law rather than administrative regulations, use [law-cornell-edu/get-us-code-section](get-us-code-section.md).
- Data comes from Cornell LII and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/law-cornell-edu/get-cfr-section.json`](../../../catalog/models/law-cornell-edu/get-cfr-section.json) · Store page: https://www.sandbase.ai/model/law-cornell-edu/get-cfr-section
