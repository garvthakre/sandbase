# California Legislative Information Code Section API: pricing, parameters and code examples

`leginfo-legislature-ca/code-section` · data API · California Legislative Information · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-legislative-information.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=leginfo-legislature-ca%2Fcode-section#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the text, legal hierarchy, enactment notes, and source URL for a California statute by providing a law code abbreviation and section number.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fcode-section#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fcode-section#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "leginfo-legislature-ca/code-section", "law_code": "EVID", "section": "310"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('leginfo-legislature-ca/code-section', {'law_code': 'EVID', 'section': '310'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("leginfo-legislature-ca/code-section", {
  "law_code": "EVID",
  "section": "310"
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
	result, err := c.Run(ctx, "leginfo-legislature-ca/code-section", sandbase.Params{
		"law_code": "EVID",
		"section": "310",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/leginfo-legislature-ca/code-section` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `section` | string | yes | Section number as cited, e.g. '2031.310', '1985.3', '12940'. A trailing dot is accepted and removed. Pattern: ^[0-9][0-9A-Za-z.]{0,19}$.  |
| `law_code` | string | yes | Code abbreviation as the site uses it (lawCode / tocCode), e.g. CCP, EVID, PEN, GOV, CONS. The 30 values are listed on codes.xhtml. Pattern: ^[A-Z]{2,4}$.  |

## Details

This API returns the current text, hierarchy, and enactment notes for a single section of California statutory law. It requires a California code abbreviation and a specific section number as inputs. The response delivers the section's plain text, structural placement, legislative history notes, and original source URL.

### Use cases

- Verify and display the active text of a cited California statute in legal drafting software.
- Inspect the legislative history notes and enactment chapter of an individual code section.
- Determine the structural placement (division, chapter, or article) of a statute within its legal code.
- Link out directly to the official California Legislative Information page for a statutory citation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/leginfo-legislature-ca/code-section" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"law_code": "EVID", "section": "310"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `law_code` | string | Yes | Code abbreviation as the site uses it (lawCode / tocCode), e.g. CCP, EVID, PEN, GOV, CONS. The 30 values are listed on codes.xhtml. Pattern: ^[A-Z]{2,4}$. |
| `section` | string | Yes | Section number as cited, e.g. '2031.310', '1985.3', '12940'. A trailing dot is accepted and removed. Pattern: ^[0-9][0-9A-Za-z.]{0,19}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code_name": "Evidence Code - EVID",
  "heading_path": [
    {
      "heading": "DIVISION 3. GENERAL PROVISIONS [300 - 413]",
      "note": "( Division 3 enacted by Stats. 1965, Ch. 299. )"
    }
  ],
  "hierarchy": {
    "article": "",
    "chapter": "2.",
    "division": "3.",
    "part": "",
    "title": ""
  },
  "history_note": "(Enacted by Stats. 1965, Ch. 299.)",
  "law_code": "EVID",
  "node_tree_path": "4.2",
  "observed_at_ms": 1798437098854,
  "section": "310",
  "source_url": "https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=EVID&sectionNum=310.",
  "text": "(a) All questions of law (including but not limited to questions concerning the construction of statutes and other writings, the admissibility of evidence, a..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code_name` | The full title and abbreviation of the California code, such as 'Evidence Code - EVID'. |
| `heading_path[].heading` | The title and section range of an enclosing structural unit, such as a division or chapter. |
| `heading_path[].note` | The enactment note associated with an enclosing division, chapter, or article. |
| `hierarchy` | Object detailing specific structural designations, including division, title, part, chapter, and article numbers. |
| `history_note` | Legislative statute citations describing when the section was enacted or amended. |
| `node_tree_path` | Dot-separated hierarchical path identifier representing the section's location in the code tree. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the section data was retrieved. |
| `source_url` | The direct URL to the section's display page on the California Legislative Information website. |
| `text` | The full statutory content of the code section as plain text. |

### Notes

- The law_code parameter must be a 2- to 4-character uppercase abbreviation matching one of the 30 recognized California codes (e.g., EVID, CCP, PEN).
- Section numbers can include letters and internal periods (e.g., '2031.310'); trailing periods are automatically trimmed.
- Use the hierarchy elements and node_tree_path with [leginfo-legislature-ca/code-article](code-article.md) to fetch neighboring sections within the same article or chapter.
- Data comes from California Legislative Information and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/leginfo-legislature-ca/code-section.json`](../../../catalog/models/leginfo-legislature-ca/code-section.json) · Store page: https://www.sandbase.ai/model/leginfo-legislature-ca/code-section
