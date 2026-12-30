# Texas Instruments Datasheet API: pricing, parameters and code examples

`ti-com/datasheet` · data API · Texas Instruments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-instruments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ti-com%2Fdatasheet#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Absolute maximum ratings, electrical characteristics, pin functions, recommended operating conditions or any other datasheet section of a TI part, or the datasheet PDF link for a part.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ti-com%2Fdatasheet#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ti-com%2Fdatasheet#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ti-com/datasheet", "part_number": "LM358"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ti-com/datasheet', {'part_number': 'LM358'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ti-com/datasheet", {
  "part_number": "LM358"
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
	result, err := c.Run(ctx, "ti-com/datasheet", sandbase.Params{
		"part_number": "LM358",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ti-com/datasheet` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted ti.com URL instead of part_number.  |
| `section` | string |  | Section number (7.1), title or title fragment (Absolute Maximum Ratings), or viewer URL slug.  |
| `part_number` | string |  | TI part number, e.g. TPS2595 (case-insensitive).  |

## Details

This API retrieves Texas Instruments datasheet metadata, tables of contents, and section contents in structured format instead of raw PDFs. It accepts a TI part number or ti.com document URL, with an optional section query to parse specific text and tables. If an HTML version is not published by TI, it provides the direct PDF download link.

### Use cases

- Extract electrical characteristics and absolute maximum ratings tables for parametric analysis.
- Parse pin configurations and pin function tables directly into component database schemas.
- Monitor datasheet revision updates and document status changes across active parts lists.
- Retrieve direct PDF download URLs and viewer links for hardware design documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ti-com/datasheet" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"part_number": "LM358"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `part_number` | string | No | TI part number, e.g. TPS2595 (case-insensitive). |
| `section` | string | No | Section number (7.1), title or title fragment (Absolute Maximum Ratings), or viewer URL slug. |
| `url` | string | No | A pasted ti.com URL instead of part_number. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dates": "June 1976 – October 2024",
  "document_status": "PRODUCTION DATA",
  "html_available": true,
  "html_url": "https://www.ti.com/document-viewer/LM358/datasheet",
  "literature_number": "SLOS068AB",
  "observed_at_ms": 1798477417557,
  "part_number": "LM358",
  "pdf_url": "https://www.ti.com/lit/gpn/LM358",
  "revision": "AB",
  "section": null,
  "sections": [
    {
      "chapter": "Features",
      "number": "1",
      "title": "Features",
      "url": "https://www.ti.com/document-viewer/LM358/datasheet/GUID-A1978388-D344-4F0E-9158-A27B65FCCF55"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `document_status` | The publication status of the document, such as 'PRODUCTION DATA'. |
| `html_available` | A boolean indicating whether the datasheet is available as structured HTML rather than PDF-only. |
| `literature_number` | TI's internal literature identifier for the document, such as 'SLOS068AB'. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the datasheet record was checked. |
| `pdf_url` | The direct URL to download the complete datasheet PDF. |
| `revision` | The document revision code, such as 'AB'. |
| `sections[].number` | The numbered section identifier from the table of contents, such as '1' or '7.1'. |
| `sections[].title` | The section or chapter heading name. |
| `sections[].url` | The web URL pointing to this specific section in the ti.com document viewer. |

### Notes

- You can query using a case-insensitive `part_number` (such as 'LM358') or by passing a pasted ti.com datasheet URL in `url`.
- Specify `section` by number (e.g. '7.1'), section name, or viewer URL slug to populate the `section` field with parsed text and tabular cell data.
- For general component specifications and parametric attributes, use [ti-com/product](product.md) or search parts with [ti-com/search](search.md).
- Data comes from Texas Instruments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ti-com/datasheet.json`](../../../catalog/models/ti-com/datasheet.json) · Store page: https://www.sandbase.ai/model/ti-com/datasheet
