# RFC Editor Document Text API: pricing, parameters and code examples

`rfc-editor/get-rfc-text` · data API · RFC Editor · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rfc-editor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rfc-editor%2Fget-rfc-text#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read normative text: the whole RFC or one numbered section (framing, handshake, security considerations).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Fget-rfc-text#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rfc-editor%2Fget-rfc-text#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rfc-editor/get-rfc-text", "rfc_number": "6455"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rfc-editor/get-rfc-text', {'rfc_number': '6455'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rfc-editor/get-rfc-text", {
  "rfc_number": "6455"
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
	result, err := c.Run(ctx, "rfc-editor/get-rfc-text", sandbase.Params{
		"rfc_number": "6455",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rfc-editor/get-rfc-text` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `format` | string |  | Format.  |
| `section` | string |  | Numbered section to return, e.g. `5` or `5.2` (txt only). Pattern: ^[0-9]{1,3}(\.[0-9]{1,3}){0,5}$.  |
| `rfc_number` | string | yes | RFC number as an integer (6455) or a string the site accepts ("6455", "RFC6455", "rfc 6455"). Pattern: ^\s*(?:[Rr][Ff][Cc][ -]?)?0*[0-9]{1,5}\s*$.  |

## Details

This API retrieves the full document or a targeted section of an RFC in plain text, HTML, or XML. It requires an RFC identifier and optionally accepts a format selector and a numbered section parameter for plain text responses.

### Use cases

- Fetch a specific numbered specification section, such as security considerations or framing rules, to minimize payload size.
- Retrieve the canonical plain text body of an RFC for offline indexing, search, or local parsing.
- Inspect the list of structured section identifiers and headings to construct a table of contents for an RFC.
- Download the raw XML or rendered HTML versions of modern RFC publications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rfc-editor/get-rfc-text" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rfc_number": "6455"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `format` | string | No | Format. |
| `rfc_number` | string | Yes | RFC number as an integer (6455) or a string the site accepts ("6455", "RFC6455", "rfc 6455"). Pattern: ^\s*(?:[Rr][Ff][Cc][ -]?)?0*[0-9]{1,5}\s*$. |
| `section` | string | No | Numbered section to return, e.g. `5` or `5.2` (txt only). Pattern: ^[0-9]{1,3}(\.[0-9]{1,3}){0,5}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_length": 162067,
  "format": "txt",
  "observed_at_ms": 1798472992404,
  "rfc_number": 6455,
  "section": null,
  "section_title": null,
  "sections": [
    {
      "id": "1",
      "title": "Introduction"
    }
  ],
  "source_url": "https://www.rfc-editor.org/rfc/rfc6455.txt",
  "text": "\n\nInternet Engineering Task Force (IETF)                          I. Fette\nRequest for Comments: 6455                                  Google, Inc.\nCategory:..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rfc_number` | The numeric RFC identifier as an integer. |
| `format` | The document format returned, such as txt, html, or xml. |
| `content_length` | The total character count or byte length of the content in the text field. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the document was retrieved. |
| `section` | The requested section number filter, or null if the full document was returned. |
| `section_title` | The heading title of the filtered section, or null if no section filter was applied. |
| `sections[].id` | The section number identifier, such as "1" or "1.2". |
| `sections[].title` | The section heading text. |
| `source_url` | The canonical URL to the raw RFC file hosted on the RFC Editor website. |
| `text` | The raw text, HTML, or XML content of the RFC or requested section. |

### Notes

- The rfc_number parameter accepts integers or formatted strings matching patterns like "6455", "RFC6455", or "rfc 6455".
- Filtering by section is only supported for the txt format; selecting a section also removes standard page headers and footers from the output text.
- Requesting a format that is not available for older RFCs (such as xml for pre-v3 publications) returns an invalid_input error listing valid formats.
- To retrieve metadata, publication dates, and author lists instead of the document body, use [rfc-editor/get-rfc](get-rfc.md).
- Data comes from RFC Editor and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rfc-editor/get-rfc-text.json`](../../../catalog/models/rfc-editor/get-rfc-text.json) · Store page: https://www.sandbase.ai/model/rfc-editor/get-rfc-text
