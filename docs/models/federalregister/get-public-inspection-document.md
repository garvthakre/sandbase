# Federal Register Get Public Inspection Document API: pricing, parameters and code examples

`federalregister/get-public-inspection-document` · data API · Federal Register · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-register.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalregister%2Fget-public-inspection-document#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for a document listed by `public_inspection_current`, or the filing record of an already published document.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fget-public-inspection-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalregister%2Fget-public-inspection-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalregister/get-public-inspection-document", "document_number": "2026-26198"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalregister/get-public-inspection-document', {'document_number': '2026-26198'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalregister/get-public-inspection-document", {
  "document_number": "2026-26198"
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
	result, err := c.Run(ctx, "federalregister/get-public-inspection-document", sandbase.Params{
		"document_number": "2026-26198",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalregister/get-public-inspection-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `document_number` | string | yes | Federal Register document number, e.g. `2026-20660`. Pattern: ^[0-9]{2,4}-[0-9A-Za-z]{1,12}$.  |

## Details

This API retrieves metadata and file links for a specific Federal Register public inspection document before or after its formal publication. It requires a single `document_number` parameter identifying the filing record. The returned payload includes filing timestamps, scheduled publication dates, issuing agencies, page metrics, and direct links to the raw text and PDF versions.

### Use cases

- Retrieve the public inspection filing metadata for an entry discovered through the current public inspection list.
- Check the scheduled official publication date and filing type for an advance regulation.
- Download pre-publication regulatory documents using direct PDF or raw text URLs.
- Verify the issuing agency, docket assignments, and subject categorizations of an upcoming rule.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalregister/get-public-inspection-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"document_number": "2026-26198"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `document_number` | string | Yes | Federal Register document number, e.g. `2026-20660`. Pattern: ^[0-9]{2,4}-[0-9A-Za-z]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agencies": [
    {
      "id": 159,
      "name": "Federal Aviation Administration",
      "parent_id": 492,
      "raw_name": "Federal Aviation Administration",
      "slug": "federal-aviation-administration",
      "url": "https://www.federalregister.gov/agencies/federal-aviation-administration"
    }
  ],
  "agency_letters": [],
  "docket_numbers": [],
  "document_number": "2026-26198",
  "editorial_note": null,
  "filed_at": "2026-12-22T11:15:00.000-05:00",
  "filing_type": "special",
  "html_url": "https://www.federalregister.gov/public-inspection/2026-26198/airworthiness-directives-airbus-helicopters",
  "last_public_inspection_issue": "2026-12-23",
  "num_pages": 12,
  "observed_at_ms": 1798442567287,
  "page_views": {
    "count": 54,
    "last_updated": "2026-12-28 02:15:04 -0500"
  },
  "pdf_file_size": 116693,
  "pdf_updated_at": "2026-12-22T11:15:09.000-05:00",
  "pdf_url": "https://public-inspection.federalregister.gov/2026-26198.pdf",
  "publication_date": "2026-12-28",
  "raw_text_url": "https://www.federalregister.gov/public-inspection/raw_text/202/626/198.txt",
  "source_url": "https://www.federalregister.gov/api/v1/public-inspection-documents/2026-26198.json",
  "subject_1": "Airworthiness Directives:",
  "subject_2": "Airbus Helicopters",
  "subject_3": null,
  "title": "Airworthiness Directives: Airbus Helicopters",
  "type": "Rule"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `document_number` | The unique Federal Register document identifier matching the requested input. |
| `title` | The official title or subject line of the filing. |
| `filed_at` | The ISO 8601 timestamp with timezone offset indicating when the document was placed on public inspection. |
| `filing_type` | The filing category classification, such as 'special' or 'regular'. |
| `publication_date` | The scheduled official publication date in YYYY-MM-DD format. |
| `agencies[].name` | The human-readable name of an agency issuing the document. |
| `num_pages` | The total page count of the document. |
| `pdf_url` | The direct web URL to download the public inspection PDF file. |
| `raw_text_url` | The direct URL to access the unformatted plain text content of the document. |
| `page_views.count` | The recorded number of views for this document's public inspection page. |

### Notes

- The `document_number` parameter must match the pattern `^[0-9]{2,4}-[0-9A-Za-z]{1,12}$` (for example, `2026-26198`).
- To discover active document numbers currently open for review, query [federalregister/public-inspection-current](public-inspection-current.md).
- For published records containing final metadata, volume designations, and official page numbers, use [federalregister/get-document](get-document.md).
- Data comes from Federal Register and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalregister/get-public-inspection-document.json`](../../../catalog/models/federalregister/get-public-inspection-document.json) · Store page: https://www.sandbase.ai/model/federalregister/get-public-inspection-document
