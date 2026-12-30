# California Legislative Information Code Article API: pricing, parameters and code examples

`leginfo-legislature-ca/code-article` · data API · California Legislative Information · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-legislative-information.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=leginfo-legislature-ca%2Fcode-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a hierarchy node from code_toc (or the hierarchy of a code_section) and need all sections under it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fcode-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fcode-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "leginfo-legislature-ca/code-article", "law_code": "EVID"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('leginfo-legislature-ca/code-article', {'law_code': 'EVID'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("leginfo-legislature-ca/code-article", {
  "law_code": "EVID"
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
	result, err := c.Run(ctx, "leginfo-legislature-ca/code-article", sandbase.Params{
		"law_code": "EVID",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/leginfo-legislature-ca/code-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `part` | string |  | Part.  |
| `title` | string |  | Title.  |
| `article` | string |  | Article as in the site URL, e.g. '2.'; for the Constitution the numeral, e.g. 'XIII A'. Default ''.  |
| `chapter` | string |  | Chapter.  |
| `division` | string |  | Division as in the site URL, e.g. '3.'; default ''.  |
| `law_code` | string | yes | Code abbreviation as the site uses it (lawCode / tocCode), e.g. CCP, EVID, PEN, GOV, CONS. The 30 values are listed on codes.xhtml. Pattern: ^[A-Z]{2,4}$.  |

## Details

This API retrieves all legal sections grouped under a specific article, chapter, or division in the California code. It requires a valid California law code abbreviation and structural hierarchy parameters such as division, chapter, or article identifiers. The response includes the statutory breadcrumb path and the section numbers, plain text, and enactment history notes for every section in that grouping.

### Use cases

- Downloading complete statutory chapters or articles for offline legal indexing.
- Fetching all child sections under a hierarchy node identified with [leginfo-legislature-ca/code-toc](code-toc.md).
- Displaying the full context and text of neighboring legal sections when a user views a single statute.
- Tracking statutory history notes and enactment citations across entire articles of California law.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/leginfo-legislature-ca/code-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"chapter": "2.", "division": "3.", "law_code": "EVID"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article` | string | No | Article as in the site URL, e.g. '2.'; for the Constitution the numeral, e.g. 'XIII A'. Default ''. |
| `chapter` | string | No | Chapter. |
| `division` | string | No | Division as in the site URL, e.g. '3.'; default ''. |
| `law_code` | string | Yes | Code abbreviation as the site uses it (lawCode / tocCode), e.g. CCP, EVID, PEN, GOV, CONS. The 30 values are listed on codes.xhtml. Pattern: ^[A-Z]{2,4}$. |
| `part` | string | No | Part. |
| `title` | string | No | Title. |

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
  "law_code": "EVID",
  "observed_at_ms": 1798442251823,
  "sections": [
    {
      "history_note": "(Enacted by Stats. 1965, Ch. 299.)",
      "section": "310",
      "text": "(a) All questions of law (including but not limited to questions concerning the construction of statutes and other writings, the admissibility of evidence, a..."
    }
  ],
  "source_url": "https://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?lawCode=EVID&division=3.&title=&part=&chapter=2.&article="
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code_name` | Full name and abbreviation of the queried California law code. |
| `heading_path[].heading` | Title and section span for an ancestor structural level, such as a division or chapter. |
| `heading_path[].note` | Enactment citation or legislative note applicable to the structural heading. |
| `hierarchy.chapter` | The chapter identifier matching the request, retaining any trailing dots. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |
| `sections[].section` | Statutory section number. |
| `sections[].text` | Full plain text of the statutory section. |
| `sections[].history_note` | Legislative history and statutory amendment citations for the individual section. |
| `source_url` | Official California Legislative Information webpage URL for this code grouping. |

### Notes

- Hierarchy parameters like `chapter`, `division`, or `article` must retain trailing punctuation (such as `2.`) as provided by [leginfo-legislature-ca/code-toc](code-toc.md) or [leginfo-legislature-ca/code-section](code-section.md).
- Hierarchy levels that do not apply to the target code location should be provided as empty strings.
- The `law_code` parameter accepts 2- to 4-letter uppercase abbreviations matching the 30 California statutory codes (e.g., `EVID`, `PEN`, `GOV`).
- Data comes from California Legislative Information and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/leginfo-legislature-ca/code-article.json`](../../../catalog/models/leginfo-legislature-ca/code-article.json) · Store page: https://www.sandbase.ai/model/leginfo-legislature-ca/code-article
