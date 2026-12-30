# NASA Technical Reports Server Get Report Text API: pricing, parameters and code examples

`ntrs-nasa/get-report-text` · data API · NASA Technical Reports Server · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-technical-reports-server.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ntrs-nasa%2Fget-report-text#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading or quoting the content of a NASA technical report found with search_reports, such as specifications, equations or design figures, without downloading the PDF.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ntrs-nasa%2Fget-report-text#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ntrs-nasa%2Fget-report-text#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ntrs-nasa/get-report-text", "id": "19830007081"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ntrs-nasa/get-report-text', {'id': '19830007081'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ntrs-nasa/get-report-text", {
  "id": "19830007081"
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
	result, err := c.Run(ctx, "ntrs-nasa/get-report-text", sandbase.Params{
		"id": "19830007081",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ntrs-nasa/get-report-text` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | NTRS citation id (digits), such as 19830007081, as a string or a number.  |
| `url` | string |  | An https://ntrs.nasa.gov/citations/<id> or /api/citations/<id> URL.  |
| `file` | string |  | File name from get_report's downloads, for citations with several files; defaults to the first file with text.  |
| `max_bytes` | number |  | Bytes of text to return per call; the window is trimmed to whole UTF-8 characters.  |
| `continuation` | string |  | Cursor (byte offset) from a previous call's continuation.  |

## Details

This API returns the extracted plain text of an NTRS document in byte-sized chunks without requiring a PDF download. It requires either the numeric NTRS citation ID or the citation URL, and can optionally accept a specific filename, a byte limit, and a continuation cursor.

### Use cases

- Extracting equations, technical specifications, or section excerpts from reports identified via [ntrs-nasa/search-reports](search-reports.md).
- Running plain-text keyword scans across lengthy historical NASA documents without downloading PDFs.
- Streaming report contents in fixed byte windows for memory-constrained text processing pipelines.
- Checking whether a citation's full text is cleared for public use before attempting to retrieve it.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ntrs-nasa/get-report-text" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "19830007081"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Cursor (byte offset) from a previous call's continuation. |
| `file` | string | No | File name from get_report's downloads, for citations with several files; defaults to the first file with text. |
| `id` | string | No | NTRS citation id (digits), such as 19830007081, as a string or a number. |
| `max_bytes` | number | No | Bytes of text to return per call; the window is trimmed to whole UTF-8 characters. |
| `url` | string | No | An https://ntrs.nasa.gov/citations/<id> or /api/citations/<id> URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bytes": 20000,
  "copyright": "GOV_PUBLIC_USE_PERMITTED",
  "file": "19830007081.pdf",
  "fulltext_permitted": true,
  "has_more": true,
  "id": "19830007081",
  "observed_at_ms": 1798442908130,
  "offset": 0,
  "pdf_url": "https://ntrs.nasa.gov/api/citations/19830007081/downloads/19830007081.pdf",
  "source_url": "https://ntrs.nasa.gov/api/citations/19830007081/downloads/19830007081.txt",
  "status": "ok",
  "text": "N83- 15352\nCHAPTER\nREPLICATING\n\nSYSTEMS\nFACTORY\n\nCONCEPTS:\nAND\n\n5.1 Introduction\nAs the cost of fossil-fuel energy continues\nto escalate\nand supplies of read...",
  "text_url": "https://ntrs.nasa.gov/api/citations/19830007081/downloads/19830007081.txt",
  "title": "Replicating systems concepts: Self-replicating lunar factory and demonstration",
  "url": "https://ntrs.nasa.gov/citations/19830007081"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `status` | Processing status of the request, returning 'ok', 'withheld_copyright', or 'no_fulltext'. |
| `text` | Extracted plain text from the document for the requested byte window, trimmed to whole UTF-8 characters. |
| `bytes` | Number of bytes allocated for the returned text window. |
| `offset` | Zero-based byte offset where this text segment starts within the source file. |
| `has_more` | Boolean indicating whether additional text remains to be fetched using a continuation cursor. |
| `copyright` | Copyright status string assigned by NTRS, such as 'GOV_PUBLIC_USE_PERMITTED'. |
| `fulltext_permitted` | Boolean indicating whether NTRS permits reading the extracted full text. |
| `file` | Filename of the source document file that text was extracted from. |
| `pdf_url` | Direct URL to download the full original PDF file from NTRS. |
| `title` | Full title of the technical report. |

### Notes

- Text is returned only when copyright is marked 'GOV_PUBLIC_USE_PERMITTED' or 'PUBLIC_USE_PERMITTED'; otherwise, 'status' returns 'withheld_copyright' alongside the PDF link.
- Requests return up to 20,000 bytes by default, configurable up to 50,000 bytes via 'max_bytes'.
- To paginate through long reports, pass the byte offset from the previous response into the 'continuation' parameter.
- For citations with multiple attached documents, use [ntrs-nasa/get-report](get-report.md) to discover available filenames and pass the desired one via the 'file' parameter.
- Data comes from NASA Technical Reports Server and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ntrs-nasa/get-report-text.json`](../../../catalog/models/ntrs-nasa/get-report-text.json) · Store page: https://www.sandbase.ai/model/ntrs-nasa/get-report-text
