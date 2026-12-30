# European Medicines Agency Documents API: pricing, parameters and code examples

`ema-europa-eu/documents` · data API · European Medicines Agency · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-medicines-agency.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ema-europa-eu%2Fdocuments#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List EMA documents for centrally authorised medicines: EPAR public assessment reports, product information (SmPC and package leaflet), medicine overviews, variation reports, risk management plans, procedural steps and…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Fdocuments#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Fdocuments#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ema-europa-eu/documents"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ema-europa-eu/documents', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ema-europa-eu/documents", {});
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
	result, err := c.Run(ctx, "ema-europa-eu/documents", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ema-europa-eu/documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Only this document type, e.g. assessment-report or product-information.  |
| `limit` | number |  | Limit.  |
| `query` | string |  | Words that must all appear, case-insensitive, in the medicine name, product number or document title, e.g. Tysabri.  |
| `cursor` | string |  | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$.  |
| `language` | string |  | Adds translation_url, the document in this EU/EEA language, e.g. de.  |
| `published_to` | string |  | First published on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `updated_since` | string |  | Last updated on or after this date, YYYY-MM-DD; catches revised product information. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_from` | string |  | First published on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `ema_product_number` | string |  | Only this medicine's documents, e.g. EMEA/H/C/000603. A number with no documents at all is not_found. Pattern: ^EMEA/[HV]/C/[0-9]{6}$.  |

## Details

This API lists European Medicines Agency (EMA) regulatory documents for centrally authorised human and veterinary medicines, including EPAR assessment reports, product information (SmPC and package leaflets), and variation reports. Results provide document types, initial publication and revision dates, language availability, and direct PDF links. You can filter results by EMA product number, text query, document type, publication or update date ranges, and language.

### Use cases

- Download the latest official Summary of Product Characteristics (SmPC) and package leaflets for a specific medicine.
- Monitor newly revised assessment and variation reports across EU medicines using update date filters.
- Locate translated PDF documentation by providing specific two-letter EU language codes.
- Archive regulatory procedural histories and orphan maintenance reports tied to an EMA product number.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ema-europa-eu/documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$. |
| `ema_product_number` | string | No | Only this medicine's documents, e.g. EMEA/H/C/000603. A number with no documents at all is not_found. Pattern: ^EMEA/[HV]/C/[0-9]{6}$. |
| `language` | string | No | Adds translation_url, the document in this EU/EEA language, e.g. de. |
| `limit` | number | No | Limit. |
| `published_from` | string | No | First published on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_to` | string | No | First published on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `query` | string | No | Words that must all appear, case-insensitive, in the medicine name, product number or document title, e.g. Tysabri. |
| `type` | string | No | Only this document type, e.g. assessment-report or product-information. |
| `updated_since` | string | No | Last updated on or after this date, YYYY-MM-DD; catches revised product information. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "license": {
    "attribution": "Source: European Medicines Agency (EMA), https://www.ema.europa.eu. Reproduced under EMA's legal notice, which requires EMA to be acknowledged as the source:...",
    "name": "EMA legal notice",
    "url": "https://www.ema.europa.eu/en/about-us/about-website/legal-notice"
  },
  "next_cursor": "10",
  "observed_at_ms": 1798473312062,
  "records": [
    {
      "ema_product_number": "EMEA/H/C/002819",
      "first_published": "2014-12-12T01:00:00Z",
      "languages": [
        "bg"
      ],
      "last_updated": "2026-12-21T17:33:00Z",
      "medicine_name": "Rezolsta",
      "reference_number": null,
      "source_url": "https://www.ema.europa.eu/en/documents/product-information/rezolsta-epar-product-information_en.pdf",
      "title": "Rezolsta : EPAR - Product Information",
      "type": "product-information",
      "type_label": "Product information (summary of product characteristics, labelling and package leaflet)"
    }
  ],
  "source_updated_at": "2026-12-28T05:49:33Z",
  "source_url": "https://www.ema.europa.eu/en/documents/report/documents-output-epar_documents_json-report_en.json",
  "total_matching": 20517
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].ema_product_number` | Official EMA regulatory identifier for the medicine, formatted as EMEA/H/C/ or EMEA/V/C/ followed by six digits. |
| `records[].medicine_name` | Brand or trade name of the authorized medicine. |
| `records[].title` | Document title as assigned by the EMA. |
| `records[].type` | Document category code, such as product-information or procedural-steps-after. |
| `records[].source_url` | Direct URL to the official document PDF hosted on the EMA website. |
| `records[].first_published` | Initial publication timestamp in ISO 8601 UTC format. |
| `records[].last_updated` | Timestamp of the most recent document revision in ISO 8601 UTC format. |
| `records[].languages[]` | Two-letter language code indicating available translations for the document. |
| `next_cursor` | Pagination cursor to supply in the cursor parameter of the next request. |
| `total_matching` | Total number of documents matching the specified filter criteria. |

### Notes

- Date filters (published_from, published_to, and updated_since) must be formatted as YYYY-MM-DD.
- Product numbers must follow the pattern ^EMEA/[HV]/C/[0-9]{6}$; querying a valid pattern that contains no documents returns a not_found error.
- Paginate through results by passing the next_cursor value into the cursor parameter on subsequent requests with identical filters.
- To retrieve core product attributes or authorization statuses before querying documents, see [ema-europa-eu/medicines](medicines.md).
- Data comes from European Medicines Agency and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ema-europa-eu/documents.json`](../../../catalog/models/ema-europa-eu/documents.json) · Store page: https://www.sandbase.ai/model/ema-europa-eu/documents
