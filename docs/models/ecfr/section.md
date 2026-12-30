# eCFR (Code of Federal Regulations) Section API: pricing, parameters and code examples

`ecfr/section` · data API · eCFR (Code of Federal Regulations) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ecfr-code-of-federal-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ecfr%2Fsection#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read a regulation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fsection#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ecfr%2Fsection#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ecfr/section", "section": "48.105", "title": "14"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ecfr/section', {'section': '48.105', 'title': '14'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ecfr/section", {
  "section": "48.105",
  "title": "14"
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
	result, err := c.Run(ctx, "ecfr/section", sandbase.Params{
		"section": "48.105",
		"title": "14",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ecfr/section` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An ecfr.gov section URL, e.g. https://www.ecfr.gov/current/title-14/chapter-I/subchapter-C/part-48/subpart-B/section-48.105 or https://www.ecfr.gov/on/2021-03-10/title-14/section-48.105. Mutually exclusive with…  |
| `date` | string |  | 'current' or YYYY-MM-DD: the text in force on that date. Pattern: ^(current\|[0-9]{4}-[0-9]{2}-[0-9]{2})$.  |
| `part` | string |  | Part number; only needed when it cannot be derived from the section number. Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$.  |
| `title` | string |  | CFR title number, 1-50, as a string ('14'). Pattern: ^[1-9][0-9]?$.  |
| `section` | string |  | Section number such as '48.105'. The part is derived from the digits before the dot unless part is given. Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$.  |

## Details

This API retrieves the full text and metadata for an individual Code of Federal Regulations (CFR) section as it existed on a specified date or in the current edition. Requests require either a combination of title and section identifiers or a direct ecfr.gov section URL. The response includes paragraph text, official citations, source notes, and the hierarchical path.

### Use cases

- Display the current legal text and paragraphs of a specific federal regulation.
- Inspect historical regulation text as it was enforced on a past date.
- Extract regulatory hierarchy details and section headings for legal research tools.
- Retrieve source and amendment note histories for tracking rule updates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ecfr/section" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"section": "48.105", "title": "14"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | 'current' or YYYY-MM-DD: the text in force on that date. Pattern: ^(current/[0-9]{4}-[0-9]{2}-[0-9]{2})$. |
| `part` | string | No | Part number; only needed when it cannot be derived from the section number. Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$. |
| `section` | string | No | Section number such as '48.105'. The part is derived from the digits before the dot unless part is given. Pattern: ^[0-9A-Za-z][0-9A-Za-z._\-]*$. |
| `title` | string | No | CFR title number, 1-50, as a string ('14'). Pattern: ^[1-9][0-9]?$. |
| `url` | string | No | An ecfr.gov section URL, e.g. https://www.ecfr.gov/current/title-14/chapter-I/subchapter-C/part-48/subpart-B/section-48.105 or https://www.ecfr.gov/on/2021-03-10/title-14/section-48.105. Mutually exclusive with title/section/part/date. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alternate_reference": "FAR 48.105",
  "ancestors": [
    {
      "descendant_range": null,
      "identifier": "14",
      "label": "Title 14—Aeronautics and Space",
      "label_description": "Aeronautics and Space",
      "label_level": "Title 14",
      "received_on": null,
      "reserved": false,
      "size": 16981676,
      "type": "title",
      "volumes": null
    }
  ],
  "citation": "14 CFR 48.105",
  "date": "2026-12-22",
  "heading": "§ 48.105 Registration: Small unmanned aircraft intended exclusively for limited recreational operations.",
  "hierarchy": {
    "appendix": null,
    "chapter": "I",
    "part": "48",
    "section": "48.105",
    "subchapter": "C",
    "subject_group": null,
    "subpart": "B",
    "subtitle": null,
    "title": "14"
  },
  "observed_at_ms": 1798442104542,
  "paragraphs": [
    "(a) Certificate of Aircraft Registration. A Certificate of Aircraft Registration issued in accordance with § 48.110 for small unmanned aircraft to be operate..."
  ],
  "part": "48",
  "received_on": "2021-04-23T06:00:04-0400",
  "requested_date": "current",
  "reserved": false,
  "section": "48.105",
  "source_note": "[Doc. No. FAA-2015-7396; Amdt. No. 48-1; 80 FR 78645, Dec. 16, 2015. Redesignated and amended by Doc. No. FAA-2019-1100; Amdt. No. 48-3, 86 FR 4504, Jan. 15,...",
  "source_url": "https://www.ecfr.gov/api/renderer/v1/content/enhanced/2026-12-22/title-14?chapter=I&subchapter=C&part=48&subpart=B&section=48.105",
  "text": "(a) Certificate of Aircraft Registration. A Certificate of Aircraft Registration issued in accordance with § 48.110 for small unmanned aircraft to be operate...",
  "title": 14,
  "url": "https://www.ecfr.gov/current/title-14/section-48.105",
  "xml_url": "https://www.ecfr.gov/api/versioner/v1/full/2026-12-22/title-14.xml?part=48&section=48.105"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `citation` | Official Code of Federal Regulations citation string combining title, code, and section. |
| `heading` | Full title and section number heading for the regulation. |
| `text` | Full rendered text of the section content as a single string. |
| `paragraphs[]` | Individual parsed paragraphs of the regulation text ordered sequentially. |
| `source_note` | Federal Register document and amendment history citations related to the section. |
| `ancestors[].label` | Display label for each structural level above the section, such as title, chapter, or subchapter. |
| `hierarchy.subpart` | Identifier for the subpart containing the section, or null if unassigned. |
| `received_on` | ISO 8601 timestamp with timezone offset indicating when the text revision was received. |
| `url` | Direct URL to view the regulation section on ecfr.gov. |

### Notes

- Requests can accept either a 'url' parameter or distinct 'title' and 'section' parameters, but the two approaches are mutually exclusive.
- Dates must be 'current' or formatted as YYYY-MM-DD; dates prior to 2017-01-03 or beyond the title's latest issue date return a not_found error.
- The 'part' parameter is optional and automatically parsed from the characters before the dot in 'section' unless explicitly provided.
- Use [ecfr/versions](versions.md) to identify valid historical dates for a section, or [ecfr/search](search.md) to locate sections by keyword.
- Data comes from eCFR (Code of Federal Regulations) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ecfr/section.json`](../../../catalog/models/ecfr/section.json) · Store page: https://www.sandbase.ai/model/ecfr/section
