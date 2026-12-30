# Regulations.gov Comment API: pricing, parameters and code examples

`regulations/comment` · data API · Regulations.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/regulations-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=regulations%2Fcomment#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Read a comment found through `comments`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fcomment#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=regulations%2Fcomment#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "regulations/comment", "comment_id": "EPA-HQ-OAR-2024-0358-0082"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('regulations/comment', {'comment_id': 'EPA-HQ-OAR-2024-0358-0082'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("regulations/comment", {
  "comment_id": "EPA-HQ-OAR-2024-0358-0082"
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
	result, err := c.Run(ctx, "regulations/comment", sandbase.Params{
		"comment_id": "EPA-HQ-OAR-2024-0358-0082",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/regulations/comment` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.regulations.gov/comment/{commentId} URL; alternative to `comment_id`.  |
| `comment_id` | string |  | Regulations.gov comment id, e.g. `EPA-HQ-OAR-2024-0358-0082`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$.  |

## Details

This API retrieves detailed metadata, full text, and file attachments for a single public submission filed on Regulations.gov. It requires either a Regulations.gov comment ID or a full comment URL. Responses include the target docket, parent document IDs, duplicate counts, posting dates, and attachment download links.

### Use cases

- Reading the full text and metadata of a comment discovered through the comments search endpoint.
- Retrieving direct download links and file sizes for PDF or document attachments submitted with a comment.
- Mapping public submissions back to their target agency document ID and parent docket.
- Verifying submission tracking numbers, postmark dates, and mass-mailing duplicate counts for regulatory audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/regulations/comment" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"comment_id": "EPA-HQ-OAR-2024-0358-0082"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `comment_id` | string | No | Regulations.gov comment id, e.g. `EPA-HQ-OAR-2024-0358-0082`. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]{1,79}$. |
| `url` | string | No | A pasted https://www.regulations.gov/comment/{commentId} URL; alternative to `comment_id`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_id": "EPA",
  "attachments": [
    {
      "abstract": "EPA Oil and Natural Gas Sector Climate Review Correction Proposed Rule Comments",
      "attachment_id": "090000648699927b",
      "doc_order": 1,
      "file_formats": [
        {
          "format": "pdf",
          "size": 295463,
          "url": "https://downloads.regulations.gov/EPA-HQ-OAR-2024-0358-0082/attachment_1.pdf"
        }
      ],
      "modify_date": "2025-02-28T13:28:34Z",
      "restrict_reason": null,
      "restrict_reason_type": null,
      "title": "Comment"
    }
  ],
  "category": null,
  "city": null,
  "comment_id": "EPA-HQ-OAR-2024-0358-0082",
  "comment_on_document_id": "EPA-HQ-OAR-2024-0358-0001",
  "comment_on_object_id": "09000064868c0258",
  "comment_text": "Please accept and consider the following comments from the State of Utah (&ldquo;the State&rdquo;), through its Public Lands Policy Coordinating Office (&ldq...",
  "country": null,
  "docket_id": "EPA-HQ-OAR-2024-0358",
  "document_type": "Public Submission",
  "duplicate_comments": 1,
  "file_formats": [],
  "government_agency": null,
  "government_agency_type": null,
  "modify_date": "2025-03-04T14:23:41Z",
  "object_id": "090000648699927a",
  "observed_at_ms": 1798476738524,
  "organization": null,
  "page_count": 1,
  "posted_date": "2025-03-04T05:00:00Z",
  "postmark_date": "2025-02-28T05:00:00Z",
  "reason_withdrawn": null,
  "receive_date": "2025-02-28T05:00:00Z",
  "state_province_region": null,
  "subtype": "Government State",
  "title": "Comment submitted by Public Lands Policy Coordinating Office (PLPCO), State of Utah",
  "tracking_number": "m7o-zfrv-l79d",
  "url": "https://www.regulations.gov/comment/EPA-HQ-OAR-2024-0358-0082",
  "withdrawn": false
}
```

### Response fields

| Field | Meaning |
|---|---|
| `comment_id` | The unique Regulations.gov identifier for the comment. |
| `comment_text` | The raw comment text as stored by Regulations.gov, containing HTML entities and formatting tags like <br/>. |
| `docket_id` | Identifier of the agency docket to which the comment was submitted. |
| `comment_on_document_id` | The document identifier of the proposed rule, notice, or document being commented on. |
| `duplicate_comments` | The count of duplicate or mass-campaign submissions consolidated under this comment record. |
| `tracking_number` | The alphanumeric receipt tracking number issued upon submission. |
| `posted_date` | ISO 8601 timestamp indicating when the agency publicly published the comment. |
| `attachments[].file_formats[].url` | Direct download URL for the attached file on downloads.regulations.gov. |
| `attachments[].file_formats[].size` | File size of the attachment in bytes. |

### Notes

- Provide either `comment_id` or `url`; submitting an unknown or invalid identifier returns a `not_found` error.
- Personal names of individual submitters are not returned; only organization, agency, or regional metadata is populated.
- Comment text preserves original HTML entities and `<br/>` tags rather than stripped plain text.
- To search and discover comment IDs for a specific docket or document, use [regulations/comments](comments.md).
- Data comes from Regulations.gov and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/regulations/comment.json`](../../../catalog/models/regulations/comment.json) · Store page: https://www.sandbase.ai/model/regulations/comment
