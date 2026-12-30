# T.C. Resmî Gazete (resmigazete.gov.tr) Get Document API: pricing, parameters and code examples

`resmigazete-gov-tr/get-document` · data API · T.C. Resmî Gazete (resmigazete.gov.tr) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/t-c-resm-gazete-resmigazete-gov-tr.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=resmigazete-gov-tr%2Fget-document#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full text of a Turkish law, regulation, or communique published in HTML on resmigazete.gov.tr.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=resmigazete-gov-tr%2Fget-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=resmigazete-gov-tr%2Fget-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "resmigazete-gov-tr/get-document", "url": "https://www.resmigazete.gov.tr/eskiler/2026/12/20261216-1.pdf"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('resmigazete-gov-tr/get-document', {'url': 'https://www.resmigazete.gov.tr/eskiler/2026/12/20261216-1.pdf'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("resmigazete-gov-tr/get-document", {
  "url": "https://www.resmigazete.gov.tr/eskiler/2026/12/20261216-1.pdf"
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
	result, err := c.Run(ctx, "resmigazete-gov-tr/get-document", sandbase.Params{
		"url": "https://www.resmigazete.gov.tr/eskiler/2026/12/20261216-1.pdf",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/resmigazete-gov-tr/get-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full resmigazete.gov.tr HTML document URL (e.g. 'https://www.resmigazete.gov.tr/eskiler/2026/12/20261216-11.htm').  |

## Details

This API retrieves and parses individual document pages from the Turkish Official Gazette (T.C. Resmî Gazete). It takes a direct resmigazete.gov.tr document URL as input and returns metadata such as the title, publication date, issue number, and extracted body text.

### Use cases

- Extracting the full text of newly published Turkish laws and regulations for legal compliance tracking.
- Archiving individual communique and regulation texts from specific historical gazette issues.
- Parsing Turkish official gazette publications into a searchable database for legal research.
- Fetching document text using URLs retrieved from daily or date-based gazette issue listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/resmigazete-gov-tr/get-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.resmigazete.gov.tr/eskiler/2026/12/20261216-1.pdf"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full resmigazete.gov.tr HTML document URL (e.g. 'https://www.resmigazete.gov.tr/eskiler/2026/12/20261216-11.htm'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "content": "%PDF-1.4 %âãÏÓ 1 0 obj << /Type/ExtGState /OPM 1 /OP true >> endobj 2 0 obj << /Type/ExtGState /OP false >> endobj 3 0 obj << /Width 354 /ColorSpace/DeviceCM...",
  "date_text": "%PDF-1.4 %âãÏÓ 1 0 obj << /Type/ExtGState /OPM 1 /OP true >> endobj 2 0 obj << /Type/ExtGState /OP false >> endobj 3 0 obj << /Width 354 /ColorSpace/DeviceCM...",
  "issue_number": null,
  "source_url": "https://www.resmigazete.gov.tr/eskiler/2026/12/20261216-1.pdf",
  "title": "%PDF-1.4 %âãÏÓ 1 0 obj << /Type/ExtGState /OPM 1 /OP true >> endobj 2 0 obj << /Type/ExtGState /OP false >> endobj 3 0 obj << /Width 354 /ColorSpace/DeviceCM..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The classification or section of the document within the gazette, or null if not identified. |
| `content` | The decoded body text of the document extracted from the source page. |
| `date_text` | The publication date string associated with the gazette entry. |
| `issue_number` | The official gazette issue number, or null if omitted or unparsed. |
| `source_url` | The full URL of the requested resmigazete.gov.tr document. |
| `title` | The heading or title of the document as extracted from the page. |

### Notes

- The API is designed for HTML document URLs (`.htm`); supplying a PDF link returns raw file data rather than structured text.
- Document URLs can be found by querying [resmigazete-gov-tr/get-issue-by-date](get-issue-by-date.md) or [resmigazete-gov-tr/get-latest-issue](get-latest-issue.md).
- Metadata attributes like `category` and `issue_number` will return `null` if the target document does not include standard metadata headers.
- Data comes from T.C. Resmî Gazete (resmigazete.gov.tr) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/resmigazete-gov-tr/get-document.json`](../../../catalog/models/resmigazete-gov-tr/get-document.json) · Store page: https://www.sandbase.ai/model/resmigazete-gov-tr/get-document
