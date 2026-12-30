# Vietnam Government Portal (Chinhphu.vn) Get Legal Document API: pricing, parameters and code examples

`chinhphu-vn/get-legal-document` · data API · Vietnam Government Portal (Chinhphu.vn) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vietnam-government-portal-chinhphu-vn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=chinhphu-vn%2Fget-legal-document#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving issuing agency, signer, effective date, abstract, and signed PDF download URL for a Vietnamese decree or circular.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=chinhphu-vn%2Fget-legal-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=chinhphu-vn%2Fget-legal-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "chinhphu-vn/get-legal-document", "document": "220567"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('chinhphu-vn/get-legal-document', {'document': '220567'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("chinhphu-vn/get-legal-document", {
  "document": "220567"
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
	result, err := c.Run(ctx, "chinhphu-vn/get-legal-document", sandbase.Params{
		"document": "220567",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/chinhphu-vn/get-legal-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `document` | string | yes | Numeric docid (e.g. '220567') or vanban.chinhphu.vn document URL.  |

## Details

This API retrieves structured metadata and downloadable file links for a specific Vietnamese legal document from vanban.chinhphu.vn. It accepts either a numeric document identifier or a full document URL as input. The response includes the document's official code, legal classification, issuing agency, signer, effective dates, and attachment URLs.

### Use cases

- Downloading signed PDF files of Vietnamese government decrees and circulars for regulatory compliance records.
- Monitoring upcoming legal enforcement milestones using issued and effective dates.
- Populating legal research databases with structured government metadata, summaries, and official titles.
- Verifying the issuing ministry and official signatory associated with a specific legal document code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/chinhphu-vn/get-legal-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"document": "220567"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `document` | string | Yes | Numeric docid (e.g. '220567') or vanban.chinhphu.vn document URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attachments": [
    "https://datafiles.chinhphu.vn/cpp/files/vbpq/2026/12/88-bxd.signed.pdf"
  ],
  "code": "88/2026/TT-BXD",
  "docid": "220567",
  "document_type": "Thông tư",
  "effective_date": "01-02-2027",
  "issued_date": "09-12-2026",
  "issuing_agency": "Bộ Xây dựng",
  "signer": "Nguyễn Xuân Sang",
  "summary": "Ban hành Danh mục chi tiết hàng hóa lưỡng dụng thuộc lĩnh vực quản lý nhà nước của Bộ Xây dựng",
  "title": "Thông tư số 88/2026/TT-BXD của Bộ Xây dựng: Ban hành Danh mục chi tiết hàng hóa lưỡng dụng thuộc lĩnh vực quản lý nhà nước của Bộ Xây dựng",
  "url": "https://vanban.chinhphu.vn/?pageid=27160&docid=220567&classid=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `attachments[]` | Download links and interactive postback strings for document attachments, such as signed PDF files. |
| `code` | Official legal document identifier, such as a decree or circular number. |
| `docid` | Unique numeric identifier for the document on the portal. |
| `document_type` | Legal classification of the document, such as circular (Thông tư) or decree (Nghị định). |
| `effective_date` | Date when the legal document enters into force, formatted as DD-MM-YYYY. |
| `issued_date` | Date when the document was officially signed and promulgated, formatted as DD-MM-YYYY. |
| `issuing_agency` | Government ministry or department responsible for issuing the document. |
| `signer` | Full name of the government official who signed the document. |
| `summary` | Brief official abstract summarizing the content and purpose of the document. |
| `title` | Full official title of the legal document. |

### Notes

- The `document` parameter accepts either an internal numeric ID (e.g., '220567') or a full vanban.chinhphu.vn document URL.
- Date values for `effective_date` and `issued_date` use the DD-MM-YYYY format.
- The `attachments` array can contain both direct HTTPS links to signed PDF files and portal JavaScript postback actions.
- To discover document IDs to pass into this endpoint, use [chinhphu-vn/list-legal-documents](list-legal-documents.md).
- Data comes from Vietnam Government Portal (Chinhphu.vn) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/chinhphu-vn/get-legal-document.json`](../../../catalog/models/chinhphu-vn/get-legal-document.json) · Store page: https://www.sandbase.ai/model/chinhphu-vn/get-legal-document
