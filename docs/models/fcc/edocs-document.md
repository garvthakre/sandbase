# FCC Edocs Document API: pricing, parameters and code examples

`fcc/edocs-document` · data API · FCC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fcc%2Fedocs-document#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a `/document/{slug}` URL or a slug from `edocs_search` and want the document's metadata and attachment links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fedocs-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fcc%2Fedocs-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fcc/edocs-document", "slug": "restoring-internet-freedom-notice-proposed-rulemaking"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fcc/edocs-document', {'slug': 'restoring-internet-freedom-notice-proposed-rulemaking'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fcc/edocs-document", {
  "slug": "restoring-internet-freedom-notice-proposed-rulemaking"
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
	result, err := c.Run(ctx, "fcc/edocs-document", sandbase.Params{
		"slug": "restoring-internet-freedom-notice-proposed-rulemaking",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fcc/edocs-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://www.fcc.gov/document/{slug} URL; alternative to `slug`.  |
| `slug` | string |  | Document slug, the last path segment of the `/document/` URL. Pattern: ^[a-z0-9][a-z0-9-]{1,200}$.  |

## Details

The FCC Edocs Document API retrieves metadata and direct attachment links for an individual Federal Communications Commission EDOCS publication. It requires either a document slug or a full FCC document URL. The response returns document classifications, issuing bureaus, adoption and release dates, formal DA or FCC identifiers, and file links in formats like PDF, DOCX, and TXT.

### Use cases

- Fetching direct download links for official FCC orders and notices across PDF, DOCX, and TXT formats.
- Looking up adoption, release, and issuance dates for specific regulatory actions.
- Mapping public document URLs and slugs to official DA or FCC docket numbers.
- Pulling detailed metadata and file attachments for slugs discovered through [fcc/edocs-search](edocs-search.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fcc/edocs-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "restoring-internet-freedom-notice-proposed-rulemaking"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Document slug, the last path segment of the `/document/` URL. Pattern: ^[a-z0-9][a-z0-9-]{1,200}$. |
| `url` | string | No | A pasted https://www.fcc.gov/document/{slug} URL; alternative to `slug`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "adopted_date": "2017-05-18T12:00:00Z",
  "attachments": [
    {
      "caption": "Notice of Proposed Rulemaking",
      "format": "docx",
      "url": "https://docs.fcc.gov/public/attachments/FCC-17-60A1.docx"
    }
  ],
  "bureaus": [
    "Wireline Competition"
  ],
  "contact": null,
  "da_fcc_number": "FCC-17-60",
  "description": "Proposes to restore the Internet to a light-touch regulatory framework by classifying broadband Internet access service as an information service and seeks c...",
  "document_type": "Notice of Proposed Rulemaking",
  "full_title": "Restoring Internet Freedom",
  "issued_date": "2017-05-23T12:00:00Z",
  "media_contact": null,
  "observed_at_ms": 1798476797499,
  "released_date": "2017-05-23T12:00:00Z",
  "slug": "restoring-internet-freedom-notice-proposed-rulemaking",
  "tags": [
    "Open Internet"
  ],
  "title": "Restoring Internet Freedom Notice of Proposed Rulemaking",
  "url": "https://www.fcc.gov/document/restoring-internet-freedom-notice-proposed-rulemaking"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `da_fcc_number` | The official FCC or DA identification number assigned to the document, such as FCC-17-60. |
| `document_type` | The regulatory classification of the item, such as Notice of Proposed Rulemaking. |
| `adopted_date` | The timestamp when the Commission voted on or adopted the item, in ISO 8601 UTC format. |
| `released_date` | The timestamp when the document was publicly issued, in ISO 8601 UTC format. |
| `attachments[]` | List of all downloadable files associated with the document. |
| `attachments[].format` | The file format extension for the attachment, such as docx, pdf, or txt. |
| `attachments[].url` | The direct HTTPS download link on docs.fcc.gov for the attachment file. |
| `bureaus[]` | List of FCC bureaus or offices responsible for drafting and releasing the document. |
| `description` | Summary text explaining the regulatory background and scope of the document. |

### Notes

- You can supply either a document slug matching `^[a-z0-9][a-z0-9-]{1,200}$` or the full `https://www.fcc.gov/document/{slug}` URL.
- If the requested slug does not correspond to an existing FCC EDOCS record, the request fails with a `not_found` status.
- Document slugs can be discovered by searching keywords or docket numbers with [fcc/edocs-search](edocs-search.md).
- Data comes from FCC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fcc/edocs-document.json`](../../../catalog/models/fcc/edocs-document.json) · Store page: https://www.sandbase.ai/model/fcc/edocs-document
