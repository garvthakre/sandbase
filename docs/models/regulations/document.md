# Regulations.gov Document API: pricing, parameters and code examples

`regulations/document` · data API · Regulations.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/regulations-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=regulations%2Fdocument#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Read a rule, proposed rule or notice you found via `documents` or `federal_register_lookup`: its files, dates and how many comments it drew.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fdocument#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fdocument#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "regulations/document", "document_id": "EPA-HQ-OAR-2024-0358-0001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('regulations/document', {'document_id': 'EPA-HQ-OAR-2024-0358-0001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("regulations/document", {
  "document_id": "EPA-HQ-OAR-2024-0358-0001"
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
	result, err := c.Run(ctx, "regulations/document", sandbase.Params{
		"document_id": "EPA-HQ-OAR-2024-0358-0001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/regulations/document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.regulations.gov/document/{documentId} URL; alternative to `document_id`.  |
| `document_id` | string |  | Regulations.gov document id, e.g. `EPA-HQ-OAR-2024-0358-0001`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$.  |

## Details

This API retrieves metadata, publication details, and direct download links for a specific Regulations.gov document. It requires either a standard Regulations.gov document ID or a full document URL. The response includes Federal Register citation data, comment window dates, associated CFR parts, attachments, and document-level comment totals.

### Use cases

- Download official PDF or HTML files for a specific proposed rule or federal notice.
- Check whether a regulatory document is currently open for public comment and verify submission deadlines.
- Track public engagement on a document by comparing received versus posted comment counts.
- Extract Federal Register citations and affected CFR parts for compliance tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/regulations/document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"document_id": "EPA-HQ-OAR-2024-0358-0001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `document_id` | string | No | Regulations.gov document id, e.g. `EPA-HQ-OAR-2024-0358-0001`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$. |
| `url` | string | No | A pasted https://www.regulations.gov/document/{documentId} URL; alternative to `document_id`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "abstract": "Federal Register for Wednesday, January 15, 2025 (90 FR 3734) (FRL-12031-01-OAR)",
  "agency_id": "EPA",
  "allow_late_comments": false,
  "attachments": [],
  "cfr_part": "40 CFR Part 60",
  "comment_end_date": "2025-03-04T04:59:59Z",
  "comment_start_date": "2025-01-15T05:00:00Z",
  "docket_id": "EPA-HQ-OAR-2024-0358",
  "document_comments_posted_count": 21,
  "document_comments_received_count": 26,
  "document_id": "EPA-HQ-OAR-2024-0358-0001",
  "document_type": "Proposed Rule",
  "effective_date": null,
  "file_formats": [
    {
      "format": "pdf",
      "size": 446071,
      "url": "https://downloads.regulations.gov/EPA-HQ-OAR-2024-0358-0001/content.pdf"
    }
  ],
  "fr_doc_num": "2024-31227",
  "fr_vol_num": "90",
  "modify_date": "2026-11-05T10:00:39Z",
  "object_id": "09000064868c0258",
  "observed_at_ms": 1798476746950,
  "open_for_comment": false,
  "original_document_id": "EPA_FRDOC_0001-31643",
  "page_count": 19,
  "posted_date": "2025-01-15T05:00:00Z",
  "reason_withdrawn": null,
  "receive_date": "2025-01-15T05:00:00Z",
  "start_end_page": "3734 - 3752",
  "subtype": null,
  "title": "Standards of Performance for New, Reconstructed, and Modified Sources and Emissions Guidelines for Existing Sources: Oil and Natural Gas Sector Climate Review",
  "url": "https://www.regulations.gov/document/EPA-HQ-OAR-2024-0358-0001",
  "withdrawn": false,
  "within_comment_period": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `document_id` | The unique Regulations.gov identifier assigned to the document, such as EPA-HQ-OAR-2024-0358-0001. |
| `docket_id` | The identifier of the parent docket that contains this document. |
| `document_type` | The classification of the document, such as 'Proposed Rule', 'Rule', or 'Notice'. |
| `cfr_part` | The Code of Federal Regulations title and part affected by this document. |
| `comment_end_date` | The ISO 8601 timestamp marking the close of the public comment period, or null if not applicable. |
| `open_for_comment` | A boolean indicating whether the document is currently accepting public comments. |
| `document_comments_posted_count` | The number of public comments received on this specific document that have been reviewed and published. |
| `document_comments_received_count` | The total number of public comments submitted against this document, including those pending review. |
| `file_formats[].url` | The direct HTTPS download URL for the document content file on downloads.regulations.gov. |
| `file_formats[].size` | The size of the document content file expressed in bytes. |

### Notes

- You must provide either `document_id` or a full document `url`; providing an unknown or invalid ID results in a `not_found` error.
- Comment counts on this endpoint (`document_comments_posted_count` and `document_comments_received_count`) reflect only this specific document; use [regulations/docket](docket.md) to inspect total comments across the entire docket.
- To find valid document IDs from search queries or Federal Register citations, use [regulations/documents](documents.md) or [regulations/federal-register-lookup](federal-register-lookup.md).
- Data comes from Regulations.gov and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/regulations/document.json`](../../../catalog/models/regulations/document.json) · Store page: https://www.sandbase.ai/model/regulations/document
