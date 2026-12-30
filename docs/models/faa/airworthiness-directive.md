# FAA public records Airworthiness Directive API: pricing, parameters and code examples

`faa/airworthiness-directive` · data API · FAA public records · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/faa-public-records.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=faa%2Fairworthiness-directive#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the details of an airworthiness directive (or any DRS document) found with `airworthiness_directive_search`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fairworthiness-directive#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=faa%2Fairworthiness-directive#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "faa/airworthiness-directive", "doc_unique_id": "786C84F8D7DD093C862573A200557D95.0001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('faa/airworthiness-directive', {'doc_unique_id': '786C84F8D7DD093C862573A200557D95.0001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("faa/airworthiness-directive", {
  "doc_unique_id": "786C84F8D7DD093C862573A200557D95.0001"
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
	result, err := c.Run(ctx, "faa/airworthiness-directive", sandbase.Params{
		"doc_unique_id": "786C84F8D7DD093C862573A200557D95.0001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/faa/airworthiness-directive` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `doc_unique_id` | string | yes | DRS document key from a search result, e.g. 786C84F8D7DD093C862573A200557D95.0001 or FR-ADFRAWD-2026-19171-0000000000.0001.  |

## Details

This API retrieves full details and associated files for a specific FAA Dynamic Regulatory System (DRS) document, such as an Airworthiness Directive, using its unique identifier. It requires a `doc_unique_id` parameter typically obtained from document search queries. The returned payload includes regulatory metadata, effective dates, docket references, and direct URLs to view or download related PDF and HTML files.

### Use cases

- Retrieve the direct PDF or HTML download link for a specific airworthiness directive.
- Verify the current regulatory status and effective compliance date of an aircraft directive.
- Inspect model applicability, docket numbers, and Federal Register citations for maintenance records.
- Check whether an airworthiness directive supersedes or is superseded by another directive.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/faa/airworthiness-directive" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"doc_unique_id": "786C84F8D7DD093C862573A200557D95.0001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doc_unique_id` | string | Yes | DRS document key from a search result, e.g. 786C84F8D7DD093C862573A200557D95.0001 or FR-ADFRAWD-2026-19171-0000000000.0001. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ad_number": "2007-24-13",
  "affected_ad": null,
  "affected_by": null,
  "cfr_part_reference": "Part 39",
  "citation": "Federal Register: November 29, 2007 (Volume 72, Number 229)",
  "citation_publish_date": "2007-11-29",
  "content_url": "https://drs.faa.gov/api/content/alf/f2e88b8c-e21d-49e1-ba8d-5229006ba489",
  "doc_name": "786C84F8D7DD093C862573A200557D95.0001.2007-24-13.pdf",
  "doc_type_label": "ADFRAWD",
  "doc_unique_id": "786C84F8D7DD093C862573A200557D95.0001",
  "docket_number": "FAA-2007-0250",
  "document_type": "AD Final Rules",
  "effective_date": "2007-12-04",
  "files": [
    {
      "content_url": "https://drs.faa.gov/api/content/alf/6acdb999-230d-4cbd-ae7d-069de241fc79",
      "doc_unique_id": "786C84F8D7DD093C862573A200557D95.0002",
      "file_id": "6acdb999-230d-4cbd-ae7d-069de241fc79",
      "file_name": "786C84F8D7DD093C862573A200557D95.0002.DRS_2007-24-13.html",
      "mime_type": "text/html"
    }
  ],
  "has_inline_html": false,
  "make": "Cirrus Design Corporation",
  "metadata": {
    "AD Number": "2007-24-13",
    "CFR Part Reference": "Part 39",
    "Citation": "Federal Register: November 29, 2007 (Volume 72, Number 229)",
    "Citation Publish Date": "11/29/2007",
    "Docket Number": "FAA-2007-0250",
    "Document Type": "AD Final Rules",
    "Effective Date": "12/04/2007",
    "Make": "Cirrus Design Corporation",
    "Model": "SR22",
    "Product Subtype": "Small Airplane",
    "Product Type": "Aircraft",
    "Status": "Current",
    "Subject": "Install a drain hole in the left and right outboard wing tips",
    "Subject Heading": "Airworthiness Directives; Cirrus Design Corporation Model SR22 Airplanes"
  },
  "mime_type": "application/pdf",
  "model": "SR22",
  "observed_at_ms": 1798441142819,
  "office": null,
  "product_subtype": "Small Airplane",
  "product_type": "Aircraft",
  "size_bytes": 28139,
  "source_url": "https://drs.faa.gov/browse/excelExternalWindow/786C84F8D7DD093C862573A200557D95.0001",
  "status": "Current",
  "subject": "Install a drain hole in the left and right outboard wing tips",
  "subject_heading": "Airworthiness Directives; Cirrus Design Corporation Model SR22 Airplanes",
  "superseded_ad": null,
  "superseded_by": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ad_number` | The official identifier assigned to the Airworthiness Directive, formatted as year-biweek-sequence (e.g., '2007-24-13'). |
| `doc_unique_id` | The unique DRS key identifying the document record in the FAA system. |
| `effective_date` | The date when the directive legally comes into force, formatted as YYYY-MM-DD. |
| `status` | The current lifecycle status of the document, such as 'Current'. |
| `content_url` | Direct URL to access or download the primary document file. |
| `files[]` | List of available file attachments associated with this directive record. |
| `files[].mime_type` | The media type of the attachment, such as 'application/pdf' or 'text/html'. |
| `metadata.Subject` | A brief summary of the mandatory maintenance action or inspection required by the directive. |
| `size_bytes` | The file size of the primary document expressed in bytes. |

### Notes

- The required `doc_unique_id` can be found using the [faa/airworthiness-directive-search](airworthiness-directive-search.md) endpoint.
- Requests with invalid or unknown `doc_unique_id` values will return a not found error.
- The `superseded_by` and `affected_ad` fields return `null` when no supersession relationships apply to the directive.
- Data comes from FAA public records and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/faa/airworthiness-directive.json`](../../../catalog/models/faa/airworthiness-directive.json) · Store page: https://www.sandbase.ai/model/faa/airworthiness-directive
