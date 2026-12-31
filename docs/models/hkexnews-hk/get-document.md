# HKEXnews Document Download API: pricing, parameters and code examples

`hkexnews-hk/get-document` · data API · HKEXnews · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/hkexnews.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=hkexnews-hk%2Fget-document#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Download (part of) a document URL returned by search_announcements, list_latest, list_ipo_applications or search_fulltext.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Fget-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=hkexnews-hk%2Fget-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "hkexnews-hk/get-document", "url": "https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0922/2026092200005.pdf"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('hkexnews-hk/get-document', {'url': 'https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0922/2026092200005.pdf'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("hkexnews-hk/get-document", {
  "url": "https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0922/2026092200005.pdf"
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
	result, err := c.Run(ctx, "hkexnews-hk/get-document", sandbase.Params{
		"url": "https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0922/2026092200005.pdf",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/hkexnews-hk/get-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Absolute https://www1.hkexnews.hk/... document URL, or its path (/listedco/listconews/sehk/2026/0922/2026092200005.pdf).  |
| `length` | number |  | Bytes to fetch (max 1 MiB); default 1024.  |
| `offset` | number |  | First byte to fetch; default 0.  |

## Details

This API retrieves binary data and metadata for files hosted on the HKEXnews platform, including announcement PDFs, prospectuses, and HTML index files. It accepts a target document URL or path along with optional byte offset and length values to fetch specific ranges. Responses return base64-encoded file contents, content headers, and the total file size.

### Use cases

- Checking total file size and PDF version without downloading the entire document.
- Downloading large listing prospectuses in sequential chunks up to 1 MiB.
- Fetching full binary files of newly published regulatory announcements for archiving.
- Extracting raw byte streams to feed into external PDF parsing and text extraction pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/hkexnews-hk/get-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0922/2026092200005.pdf"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `length` | number | No | Bytes to fetch (max 1 MiB); default 1024. |
| `offset` | number | No | First byte to fetch; default 0. |
| `url` | string | Yes | Absolute https://www1.hkexnews.hk/... document URL, or its path (/listedco/listconews/sehk/2026/0922/2026092200005.pdf). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "byte_count": 1024,
  "complete": false,
  "content_type": "application/pdf",
  "data_base64": "JVBERi0xLjYNJeLjz9MNCjI0MTMgMCBvYmoNPDwvRmlsdGVyL0ZsYXRlRGVjb2RlL0ZpcnN0IDcvTGVuZ3RoIDE1NS9OIDEvVHlwZS9PYmpTdG0+PnN0cmVhbQ0KaN5UjE8LgjAUwL/Kbm4E7r0poiGC5C0Co...",
  "http_status": 206,
  "last_modified": "Mon, 21 Sep 2026 22:12:16 GMT",
  "observed_at_ms": 1798474723798,
  "pdf_version": "1.6",
  "range_end": 1023,
  "range_start": 0,
  "total_bytes": 5929209,
  "url": "https://www1.hkexnews.hk/listedco/listconews/sehk/2026/0922/2026092200005.pdf"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `byte_count` | Number of bytes returned in this response chunk. |
| `complete` | Boolean flag indicating whether the returned data represents the entire document. |
| `content_type` | MIME type of the target file, such as application/pdf. |
| `data_base64` | Base64-encoded binary payload for the requested byte range. |
| `http_status` | HTTP status code returned by the storage server, typically 206 for partial content or 200 for full files. |
| `last_modified` | HTTP date string indicating when the file was last updated on the server. |
| `pdf_version` | Detected PDF specification version parsed from the document header, or null if not a PDF. |
| `range_start` | Zero-based index of the first byte included in this slice. |
| `range_end` | Zero-based index of the final byte included in this slice. |
| `total_bytes` | Total size of the complete document in bytes. |

### Notes

- Target URLs and paths can be retrieved using [hkexnews-hk/search-announcements](search-announcements.md) or [hkexnews-hk/list-latest](list-latest.md).
- The `length` parameter defaults to 1024 bytes and cannot exceed 1 MiB (1,048,576 bytes) per request.
- The `url` parameter accepts either an absolute URL starting with `https://www1.hkexnews.hk/` or an absolute root path such as `/listedco/...`.
- Data comes from HKEXnews and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/hkexnews-hk/get-document.json`](../../../catalog/models/hkexnews-hk/get-document.json) · Store page: https://www.sandbase.ai/model/hkexnews-hk/get-document
