# TenderNed Get Notice Documents API: pricing, parameters and code examples

`tenderned-nl/get-notice-documents` · data API · TenderNed · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenderned.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenderned-nl%2Fget-notice-documents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After get_notice, when the caller needs the tender documents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Fget-notice-documents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenderned-nl%2Fget-notice-documents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenderned-nl/get-notice-documents", "publication_id": "443070"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenderned-nl/get-notice-documents', {'publication_id': '443070'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenderned-nl/get-notice-documents", {
  "publication_id": "443070"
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
	result, err := c.Run(ctx, "tenderned-nl/get-notice-documents", sandbase.Params{
		"publication_id": "443070",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenderned-nl/get-notice-documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.tenderned.nl/aankondigingen/overzicht/{publicatieId} URL (tabs, query strings and fragments are ignored).  |
| `publication_id` | string |  | TenderNed `publicatieId` of one notice version, e.g. `443070` (from a search_notices row or the public URL). Pattern: ^[0-9]{1,12}$.  |

## Details

Returns the list of public documents attached to a specific TenderNed procurement notice, including direct download links and an archive URL for all files. It requires either a numerical publication ID or the full TenderNed notice URL.

### Use cases

- Downloading procurement specifications and appendices after discovering a notice via the search API.
- Checking for updated documents or information notices (nota van inlichtingen) issued during an active tender.
- Fetching the all-documents ZIP archive for offline processing or archiving.
- Retrieving the official notice publication PDF for compliance records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenderned-nl/get-notice-documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"publication_id": "443070"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `publication_id` | string | No | TenderNed `publicatieId` of one notice version, e.g. `443070` (from a search_notices row or the public URL). Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A pasted https://www.tenderned.nl/aankondigingen/overzicht/{publicatieId} URL (tabs, query strings and fragments are ignored). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 59,
  "country": "NL",
  "documents": [
    {
      "category": {
        "code": "DOC",
        "label": "Aanbestedingsdocumenten"
      },
      "document_id": "a32d0a7ea1f629cb30cc75c6e8b39fcc",
      "download_id": "15076286",
      "download_url": "https://www.tenderned.nl/papi/tenderned-rs-tns/v2/publicaties/443070/documenten/15076286/content",
      "file_type": {
        "code": "xlsx",
        "label": "Excel 2007"
      },
      "name": "Bijlage B.2 - Prijzenblad Totaal prijs Uitwerking centrumplannen Teylingen 20261019",
      "published_date": "2026-10-19",
      "size_bytes": 14872,
      "virus_flagged": false
    }
  ],
  "language": "nl",
  "observed_at_ms": 1798476632044,
  "publication_id": "443070",
  "source_url": "https://www.tenderned.nl/aankondigingen/overzicht/443070/documenten",
  "time_zone": "Europe/Amsterdam",
  "zip_url": "https://www.tenderned.nl/papi/tenderned-rs-tns/v2/publicaties/443070/documenten/zip"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of public documents available for this notice publication. |
| `documents[].category.code` | Internal short code representing the document type, such as DOC, NVI, or ANK. |
| `documents[].name` | The filename or descriptive title of the document as uploaded to TenderNed. |
| `documents[].download_url` | Direct HTTPS URL to download the individual file without authentication. |
| `documents[].file_type.code` | File extension and format code, such as xlsx or pdf. |
| `documents[].published_date` | The date the file was published, formatted as YYYY-MM-DD. |
| `documents[].size_bytes` | Total size of the document file in bytes. |
| `documents[].virus_flagged` | Boolean flag indicating whether the file was marked as infected during malware scanning. |
| `zip_url` | Direct HTTPS URL to download all public documents for this notice in a single ZIP file. |

### Notes

- Provide either `publication_id` (a 1 to 12 digit string) or a full TenderNed URL; extra URL fragments or query parameters are stripped automatically.
- Typically invoked after identifying notices with [tenderned-nl/search-notices](search-notices.md) or retrieving publication details with [tenderned-nl/get-notice](get-notice.md).
- If a valid notice has no public documents attached, the response returns an empty `documents` array with a `count` of 0; invalid IDs return a not found error.
- `download_url` and `zip_url` point to external binary endpoints on tenderned.nl and do not require authentication headers.
- Data comes from TenderNed and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenderned-nl/get-notice-documents.json`](../../../catalog/models/tenderned-nl/get-notice-documents.json) · Store page: https://www.sandbase.ai/model/tenderned-nl/get-notice-documents
