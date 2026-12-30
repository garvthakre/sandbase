# FCC Equipment Authorization Get Application Exhibits API: pricing, parameters and code examples

`apps-fcc/get-application-exhibits` · data API · FCC Equipment Authorization · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc-equipment-authorization.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-fcc%2Fget-application-exhibits#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_authorizations or lookup_fcc_id, with a row's application_id and fcc_id, to list test reports, photos, manuals and other exhibits of a filing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Fget-application-exhibits#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Fget-application-exhibits#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-fcc/get-application-exhibits", "application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==", "fcc_id": "IPH-10A154"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-fcc/get-application-exhibits', {'application_id': 'q1dhN6Wq1ePi3QQOGoeGRQ==', 'fcc_id': 'IPH-10A154'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-fcc/get-application-exhibits", {
  "application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==",
  "fcc_id": "IPH-10A154"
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
	result, err := c.Run(ctx, "apps-fcc/get-application-exhibits", sandbase.Params{
		"application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==",
		"fcc_id": "IPH-10A154",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-fcc/get-application-exhibits` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `fcc_id` | string | yes | FCC ID: grantee code (3 characters, or 5 when it starts with 2) followed by the product code, hyphen included when the ID has one, e.g. IPH-10A154, BCG-E9187A, 2AAMI-XYZ1.  |
| `application_id` | string | yes | Opaque base64 filing token as printed in search results (e.g. q1dhN6Wq1ePi3QQOGoeGRQ==); a percent-encoded copy from a URL is accepted.  |

## Details

This endpoint returns the complete list of exhibits associated with an FCC equipment authorization application, including test reports, user manuals, schematics, and photos. It requires an application ID token and an FCC ID, which can be retrieved from authorization search results. Publicly accessible files include direct download URLs, while confidential submissions retain metadata but have null attachment identifiers.

### Use cases

- Download publicly accessible compliance test reports and external product photos for a certified device.
- Audit the confidentiality status of sensitive engineering documentation like schematics and block diagrams.
- Track document submission and availability dates across the lifecycle of an authorization filing.
- Verify whether specific exhibits have been superseded by newer filings or amendments.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-fcc/get-application-exhibits" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==", "fcc_id": "IPH-10A154"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `application_id` | string | Yes | Opaque base64 filing token as printed in search results (e.g. q1dhN6Wq1ePi3QQOGoeGRQ==); a percent-encoded copy from a URL is accepted. |
| `fcc_id` | string | Yes | FCC ID: grantee code (3 characters, or 5 when it starts with 2) followed by the product code, hyphen included when the ID has one, e.g. IPH-10A154, BCG-E9187A, 2AAMI-XYZ1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==",
  "exhibits": [
    {
      "attachment_id": "9169039",
      "attachment_url": "https://apps.fcc.gov/eas/GetApplicationAttachment.html?id=9169039",
      "date_available": "2026-03-27",
      "date_submitted": "2026-03-26",
      "description": "Attestation Statement Part 2.911(d)(7)",
      "display_type": "pdf",
      "exhibit_type": "Attestation Statements",
      "file_size_bytes": 145932,
      "file_type": "Adobe Acrobat PDF",
      "permanent_confidential": false,
      "short_term_confidential": false,
      "superseded": false
    }
  ],
  "fcc_id": "IPH-10A154",
  "observed_at_ms": 1798437079438,
  "public_count": 13,
  "total_count": 17,
  "urls": {
    "exhibits": "https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=N&application_id=q1dhN6Wq1ePi3QQOGoeGRQ%3D%3D&f...",
    "exhibits_summary": "https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Sum&calledFromFrame=N&RequestTimeout=500&application_id=q1dhN6Wq1ePi3QQOGoeGRQ%3D%3D&fcc_id..."
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `application_id` | The base64-encoded application identifier token provided in the request. |
| `fcc_id` | The FCC ID of the certified product, consisting of the grantee code and product code. |
| `public_count` | The total number of exhibits in the application that are publicly accessible for download. |
| `total_count` | The total count of all exhibits submitted under the application, including confidential files. |
| `exhibits[].attachment_id` | The unique numerical identifier for the file attachment, which is null for confidential records. |
| `exhibits[].attachment_url` | The direct URL to download the exhibit file, which is null if the file is confidential. |
| `exhibits[].exhibit_type` | The category classification of the submitted document, such as Attestation Statements or Block Diagram. |
| `exhibits[].file_size_bytes` | The size of the uploaded exhibit file in bytes. |
| `exhibits[].permanent_confidential` | Boolean flag indicating whether the exhibit is granted permanent confidentiality protection. |
| `exhibits[].superseded` | Boolean flag indicating whether this document version has been replaced by a later submission. |

### Notes

- Retrieve the required `application_id` and `fcc_id` by first querying [apps-fcc/search-authorizations](search-authorizations.md) or [apps-fcc/lookup-fcc-id](lookup-fcc-id.md).
- The `application_id` accepts either raw base64 strings or standard percent-encoded URL values.
- Confidential exhibits (permanent or short-term) report file metadata such as size and type, but `attachment_id`, `attachment_url`, and `date_available` remain null.
- If the provided `application_id` cannot be resolved by the underlying system, the request returns a not_found error.
- Data comes from FCC Equipment Authorization and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-fcc/get-application-exhibits.json`](../../../catalog/models/apps-fcc/get-application-exhibits.json) · Store page: https://www.sandbase.ai/model/apps-fcc/get-application-exhibits
