# GovInfo Uscode Section API: pricing, parameters and code examples

`govinfo/uscode-section` · data API · GovInfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govinfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govinfo%2Fuscode-section#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up metadata, document links, and granule IDs for a specific US Code citation by title and section number, with optional edition year filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fuscode-section#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fuscode-section#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govinfo/uscode-section", "section": "2256", "title": 18}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govinfo/uscode-section', {'section': '2256', 'title': 18})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govinfo/uscode-section", {
  "section": "2256",
  "title": 18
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
	result, err := c.Run(ctx, "govinfo/uscode-section", sandbase.Params{
		"section": "2256",
		"title": 18,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govinfo/uscode-section` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Edition year (main editions 1994-2024 and later supplements as published). Omit for the most recent edition.  |
| `title` | number | yes | U.S. Code title number.  |
| `section` | string | yes | Section number as cited, e.g. `2256`, `1395w-4`, `78o`. Pattern: ^[0-9][0-9A-Za-z.\-]{0,19}$.  |
| `appendix` | boolean |  | Look in the title's appendix instead of the main title.  |

## Details

This API retrieves metadata, identifiers, and direct document links for a specific United States Code section citation within a given edition year. It requires a title number and a section identifier, with an optional edition year and appendix flag. If the year is omitted, the API defaults to the most recent available edition.

### Use cases

- Locate the official GovInfo PDF or HTML download link for a known citation such as 18 U.S.C. 2256.
- Retrieve the package ID and granule ID needed to fetch full text from [govinfo/document-text](document-text.md).
- Extract statutory context such as the chapter hierarchy, section heading, and first page number for a legal reference.
- Verify whether a specific code section existed in a historical edition year of the United States Code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govinfo/uscode-section" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"section": "2256", "title": 18, "year": 2023}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `appendix` | boolean | No | Look in the title's appendix instead of the main title. |
| `section` | string | Yes | Section number as cited, e.g. `2256`, `1395w-4`, `78o`. Pattern: ^[0-9][0-9A-Za-z.\-]{0,19}$. |
| `title` | number | Yes | U.S. Code title number. |
| `year` | number | No | Edition year (main editions 1994-2024 and later supplements as published). Omit for the most recent edition. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "appendix": false,
  "details_url": "https://www.govinfo.gov/app/details/USCODE-2023-title18/USCODE-2023-title18-partI-chap110-sec2256",
  "edition_year": 2023,
  "first_page": "530",
  "granule_id": "USCODE-2023-title18-partI-chap110-sec2256",
  "heading": "Definitions for chapter",
  "html_size": "11.9 KB",
  "html_url": "https://www.govinfo.gov/content/pkg/USCODE-2023-title18/html/USCODE-2023-title18-partI-chap110-sec2256.htm",
  "line1": "18 U.S.C. 2256 - Definitions for chapter",
  "line2": "United States Code. Title 18: CRIMES AND CRIMINAL PROCEDURE. CHAPTER 110: SEXUAL EXPLOITATION AND OTHER ABUSE OF CHILDREN. Edition 2023.",
  "observed_at_ms": 1798442946206,
  "package_id": "USCODE-2023-title18",
  "pdf_size": "142.2 KB",
  "pdf_url": "https://www.govinfo.gov/content/pkg/USCODE-2023-title18/pdf/USCODE-2023-title18-partI-chap110-sec2256.pdf",
  "requested_edition": "2023",
  "section": "2256",
  "title": 18
}
```

### Response fields

| Field | Meaning |
|---|---|
| `granule_id` | The unique GovInfo identifier for this specific section granule, such as 'USCODE-2023-title18-partI-chap110-sec2256'. |
| `package_id` | The identifier for the parent publication package representing the full title and edition year. |
| `heading` | The official text heading or subject title of the section. |
| `edition_year` | The 4-digit integer publication year of the United States Code edition resolved by the query. |
| `first_page` | The starting page number where this section begins in the printed edition volume. |
| `html_url` | The direct web URL to view or download the section in HTML format. |
| `pdf_url` | The direct web URL to download the section as a standalone PDF document. |
| `line2` | A text summary of the statutory hierarchy showing the title name, chapter name, and edition year. |
| `appendix` | A boolean indicating whether the retrieved section is located in the title's appendix rather than the main title body. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the lookup data was observed. |

### Notes

- The `section` parameter must match the pattern `^[0-9][0-9A-Za-z.\-]{0,19}$`, supporting complex numbers like `1395w-4` and `78o`.
- If a section does not exist in the selected edition, the response status indicates `not_found`.
- To retrieve historical editions of a citation across all available years, use [govinfo/uscode-section-versions](uscode-section-versions.md).
- Data comes from GovInfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govinfo/uscode-section.json`](../../../catalog/models/govinfo/uscode-section.json) · Store page: https://www.sandbase.ai/model/govinfo/uscode-section
