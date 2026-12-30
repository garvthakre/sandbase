# California Legislative Information Code Toc API: pricing, parameters and code examples

`leginfo-legislature-ca/code-toc` · data API · California Legislative Information · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/california-legislative-information.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=leginfo-legislature-ca%2Fcode-toc#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need to browse or enumerate a code, or find the article that holds a section range before calling code_article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fcode-toc#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=leginfo-legislature-ca%2Fcode-toc#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "leginfo-legislature-ca/code-toc", "law_code": "EVID"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('leginfo-legislature-ca/code-toc', {'law_code': 'EVID'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("leginfo-legislature-ca/code-toc", {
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
	result, err := c.Run(ctx, "leginfo-legislature-ca/code-toc", sandbase.Params{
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

Same call via the path form: `POST /v1/api/leginfo-legislature-ca/code-toc` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `law_code` | string | yes | Code abbreviation as the site uses it (lawCode / tocCode), e.g. CCP, EVID, PEN, GOV, or CONS for the Constitution. The 30 values are listed on codes.xhtml. Pattern: ^[A-Z]{2,4}$.  |

## Details

This API retrieves the complete table of contents for a specified California legal code in a single request. It accepts a standard code abbreviation and outputs every division, part, title, chapter, and article node within that code. The returned structure includes structural hierarchy parameters, section ranges, tree depth, and indicators marking leaf nodes.

### Use cases

- Map the full hierarchical structure of a California legal code for navigation menus or index building.
- Locate the correct parent division, chapter, or article covering a specific section range before fetching content.
- Identify leaf nodes and extract their hierarchy parameters to request text using [leginfo-legislature-ca/code-article](code-article.md).
- Audit structural additions or changes across California code titles by enumerating all current structural units.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/leginfo-legislature-ca/code-toc" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"law_code": "EVID"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `law_code` | string | Yes | Code abbreviation as the site uses it (lawCode / tocCode), e.g. CCP, EVID, PEN, GOV, or CONS for the Constitution. The 30 values are listed on codes.xhtml. Pattern: ^[A-Z]{2,4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code_name": "EVIDENCE CODE",
  "law_code": "EVID",
  "nodes": [
    {
      "depth": 1,
      "heading": "DIVISION 1. PRELIMINARY PROVISIONS AND CONSTRUCTION",
      "hierarchy": {
        "article": "",
        "chapter": "",
        "division": "1.",
        "part": "",
        "title": ""
      },
      "leaf": true,
      "section_range": "1-12",
      "source_url": "https://leginfo.legislature.ca.gov/faces/codes_displayText.xhtml?lawCode=EVID&division=1.&title=&part=&chapter=&article="
    }
  ],
  "observed_at_ms": 1798437099353,
  "source_url": "https://leginfo.legislature.ca.gov/faces/codedisplayexpand.xhtml?tocCode=EVID"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code_name` | The full official name of the California code (e.g., 'EVIDENCE CODE'). |
| `law_code` | The standardized uppercase abbreviation of the legal code (e.g., 'EVID'). |
| `nodes[]` | A list of all structural hierarchy units (divisions, chapters, articles) within the code. |
| `nodes[].depth` | The integer nesting level of the node in the code's structural tree, starting at 1 for top-level divisions. |
| `nodes[].heading` | The official label and title of the structural unit, such as 'DIVISION 1. PRELIMINARY PROVISIONS AND CONSTRUCTION'. |
| `nodes[].hierarchy` | An object containing the specific division, part, title, chapter, and article designations defining this node's location. |
| `nodes[].leaf` | A boolean indicating whether the node is a terminal leaf containing statutory text directly rather than sub-branches. |
| `nodes[].section_range` | The inclusive range of code sections contained within the node, formatted as start and end numbers separated by a hyphen. |
| `nodes[].source_url` | The source legislative website URL corresponding to this branch or leaf node. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the code structure was retrieved. |

### Notes

- The required `law_code` parameter must be a 2 to 4 letter uppercase abbreviation (e.g., `EVID`, `CCP`, `PEN`, or `CONS` for the California Constitution).
- When `nodes[].leaf` is true, the node contains readable statutory text that can be queried directly via [leginfo-legislature-ca/code-article](code-article.md) using the values in `nodes[].hierarchy`.
- For the California Constitution (`CONS`), nodes represent articles directly and store the Roman numeral designation (such as 'XIII A') in the article field.
- Data comes from California Legislative Information and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/leginfo-legislature-ca/code-toc.json`](../../../catalog/models/leginfo-legislature-ca/code-toc.json) · Store page: https://www.sandbase.ai/model/leginfo-legislature-ca/code-toc
