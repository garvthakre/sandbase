# GovInfo Document Details API: pricing, parameters and code examples

`govinfo/document-details` · data API · GovInfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/govinfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=govinfo%2Fdocument-details#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `search`, `uscode_section`, `uscode_section_versions` or `browse_collection` returned a `package_id` (and optionally `granule_id`), or when a user pastes a govinfo.gov details URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fdocument-details#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=govinfo%2Fdocument-details#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "govinfo/document-details", "granule_id": "USCODE-2024-title18-partI-chap110-sec2256", "package_id": "USCODE-2024-title18"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('govinfo/document-details', {'granule_id': 'USCODE-2024-title18-partI-chap110-sec2256', 'package_id': 'USCODE-2024-title18'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("govinfo/document-details", {
  "granule_id": "USCODE-2024-title18-partI-chap110-sec2256",
  "package_id": "USCODE-2024-title18"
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
	result, err := c.Run(ctx, "govinfo/document-details", sandbase.Params{
		"granule_id": "USCODE-2024-title18-partI-chap110-sec2256",
		"package_id": "USCODE-2024-title18",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/govinfo/document-details` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A govinfo.gov details URL (`/app/details/{package_id}[/{granule_id}]`) instead of the ids.  |
| `granule_id` | string |  | Granule id within the package, e.g. `USCODE-2024-title18-partI-chap110-sec2256`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{1,160}$.  |
| `package_id` | string |  | Package id, e.g. `USCODE-2024-title18`, `PLAW-115publ299`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{1,120}$.  |

## Details

This API retrieves comprehensive metadata and file links for a specific GovInfo document package or sub-document granule. It requires either an explicit `package_id` (and optional `granule_id`) or a valid GovInfo details URL. The response includes formatted citations, document hierarchy context, download URLs with file sizes, and catalog metadata.

### Use cases

- Fetch direct PDF, HTML, or raw XML download URLs for a specific legal document.
- Retrieve standard Bluebook and Chicago citation strings for a U.S. Code section or public law.
- Parse structured metadata tables and legislative context after discovering a package ID via search.
- Resolve user-submitted govinfo.gov details URLs into structured catalog information.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/govinfo/document-details" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"granule_id": "USCODE-2024-title18-partI-chap110-sec2256", "package_id": "USCODE-2024-title18"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `granule_id` | string | No | Granule id within the package, e.g. `USCODE-2024-title18-partI-chap110-sec2256`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{1,160}$. |
| `package_id` | string | No | Package id, e.g. `USCODE-2024-title18`, `PLAW-115publ299`. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{1,120}$. |
| `url` | string | No | A govinfo.gov details URL (`/app/details/{package_id}[/{granule_id}]`) instead of the ids. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "citations": {
    "bluebook": "Definitions for chapter, U.S. Code 18 § 2256 (2024)",
    "chicago": "Definitions for chapter, U.S. Code 18 (2024), § 2256."
  },
  "collection": "USCODE",
  "context": {
    "edition_year": "2024",
    "search_path": "Title 18/Part I/Chapter 110/Sec. 2256",
    "title_number": "18"
  },
  "date_issued": "2024-12-31",
  "details_url": "https://www.govinfo.gov/app/details/USCODE-2024-title18/USCODE-2024-title18-partI-chap110-sec2256",
  "download": {
    "html_url": "https://www.govinfo.gov/content/pkg/USCODE-2024-title18/html/USCODE-2024-title18-partI-chap110-sec2256.htm",
    "mods_url": "https://www.govinfo.gov/metadata/granule/USCODE-2024-title18/USCODE-2024-title18-partI-chap110-sec2256/mods.xml",
    "pdf_size": "142.5 KB",
    "pdf_url": "https://www.govinfo.gov/content/pkg/USCODE-2024-title18/pdf/USCODE-2024-title18-partI-chap110-sec2256.pdf",
    "premis_url": "https://www.govinfo.gov/metadata/pkg/USCODE-2024-title18/premis.xml",
    "text_size": "11.9 KB",
    "zip_url": "https://www.govinfo.gov/content/pkg/USCODE-2024-title18.zip"
  },
  "government_authors": [
    "Congress"
  ],
  "granule_id": "USCODE-2024-title18-partI-chap110-sec2256",
  "language": "eng",
  "metadata": [
    {
      "name": "Publication Title",
      "values": [
        "United States Code, 2024 Edition, Title 18 - CRIMES AND CRIMINAL PROCEDURE"
      ]
    }
  ],
  "observed_at_ms": 1798442937039,
  "package_id": "USCODE-2024-title18",
  "publisher": "U.S. Government Publishing Office",
  "title": "18 U.S.C. 2256 - Definitions for chapter"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official document title as indexed by GovInfo, such as section number and heading. |
| `package_id` | The unique top-level identifier for the publication package. |
| `granule_id` | The sub-document identifier within the parent package, present when inspecting a specific granule. |
| `collection` | The publication collection code, such as 'USCODE' or 'PLAW'. |
| `citations.bluebook` | The generated standard legal citation string formatted according to the Bluebook manual. |
| `context.search_path` | The structural hierarchy path of the document, such as Title/Part/Chapter/Section. |
| `date_issued` | The publication date of the document in YYYY-MM-DD format. |
| `download.pdf_url` | Direct URL to download the document as a PDF file. |
| `download.pdf_size` | Human-readable file size of the PDF version, including units (e.g., '142.5 KB'). |
| `metadata[].values` | Array of string values associated with a specific metadata field category. |

### Notes

- You can identify the document using either `package_id` (with optional `granule_id`) or by passing a full govinfo.gov details URL in the `url` parameter.
- Unknown identifiers or invalid URL inputs return a `not_found` error status.
- To find valid `package_id` and `granule_id` values, use [govinfo/search](search.md) or [govinfo/browse-collection](browse-collection.md).
- Data comes from GovInfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/govinfo/document-details.json`](../../../catalog/models/govinfo/document-details.json) · Store page: https://www.sandbase.ai/model/govinfo/document-details
