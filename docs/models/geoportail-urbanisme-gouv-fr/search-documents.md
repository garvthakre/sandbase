# Géoportail de l'Urbanisme Search Documents API: pricing, parameters and code examples

`geoportail-urbanisme-gouv-fr/search-documents` · data API · Géoportail de l'Urbanisme · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/g-oportail-de-l-urbanisme.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geoportail-urbanisme-gouv-fr%2Fsearch-documents#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding active zoning plans and public-utility servitudes for a French municipality or department.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geoportail-urbanisme-gouv-fr%2Fsearch-documents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geoportail-urbanisme-gouv-fr%2Fsearch-documents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geoportail-urbanisme-gouv-fr/search-documents", "grid": "33063"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geoportail-urbanisme-gouv-fr/search-documents', {'grid': '33063'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geoportail-urbanisme-gouv-fr/search-documents", {
  "grid": "33063"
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
	result, err := c.Run(ctx, "geoportail-urbanisme-gouv-fr/search-documents", sandbase.Params{
		"grid": "33063",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geoportail-urbanisme-gouv-fr/search-documents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `grid` | string | yes | French INSEE municipality code (e.g. '75056' for Paris, '33063' for Bordeaux) or department code (e.g. '50').  |
| `limit` | number |  | Maximum number of documents to return (default 20).  |
| `doc_type` | string |  | Optional document type filter (e.g. 'PLU', 'PSMV', 'SUP', 'SCOT', 'CC').  |

## Details

This API searches active French urban planning and public servitude documents, such as local development plans (PLU) and public-utility easements (SUP). It requires an INSEE municipality or department code and supports optional filtering by document type. Responses provide document metadata, legal statuses, servitude classifications, and document identifiers.

### Use cases

- Identifying active local urban zoning regulations (PLU) for a specific municipality prior to property development.
- Checking public-utility servitudes (SUP), such as flood prevention infrastructure or road alignment constraints, on a parcel.
- Retrieving unique document IDs to download full planning dossiers and associated GIS layers.
- Auditing municipal planning documents by verifying their legal and operational statuses.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geoportail-urbanisme-gouv-fr/search-documents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"grid": "33063"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `doc_type` | string | No | Optional document type filter (e.g. 'PLU', 'PSMV', 'SUP', 'SCOT', 'CC'). |
| `grid` | string | Yes | French INSEE municipality code (e.g. '75056' for Paris, '33063' for Bordeaux) or department code (e.g. '50'). |
| `limit` | number | No | Maximum number of documents to return (default 20). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "grid": "33063",
  "results": [
    {
      "bbox": [
        -0.5504649
      ],
      "doc_type": "SUP",
      "effective_status": "EN_VIGUEUR",
      "grid_name": "33063",
      "grid_title": "BORDEAUX",
      "grid_type": "municipality",
      "id": "9ec81275462c4226fdeba75d8b0b8b40",
      "legal_status": "APPROVED",
      "name": "243300316_SUP_33063_PM7",
      "original_name": "243300316_PM7_33063_20250717",
      "publication_date": "03/10/2025 09:17:07",
      "status": "document.production",
      "sup_category_code": "PM7",
      "sup_category_label": "Servitudes relatives aux ouvrages ou infrastructures permettant de prévenir les inondations ou les submersions",
      "update_date": "03/10/2025 09:17:07",
      "url": "https://www.geoportail-urbanisme.gouv.fr/api/document/9ec81275462c4226fdeba75d8b0b8b40/details"
    }
  ],
  "total_matched": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `grid` | The queried French INSEE municipality code or department code. |
| `total_matched` | Total count of active planning documents matching the search criteria. |
| `results[].id` | Unique alphanumeric identifier of the document record. |
| `results[].doc_type` | Urban planning document type, such as SUP, PLU, PSMV, SCOT, or CC. |
| `results[].effective_status` | Operational enforcement status of the document, such as EN_VIGUEUR. |
| `results[].legal_status` | Administrative legal validation state, such as APPROVED. |
| `results[].bbox` | Spatial bounding box coordinates defining the geographical extent of the document. |
| `results[].sup_category_code` | Public-utility servitude classification code (e.g. PM7 for flood prevention, EL7 for road alignment) when doc_type is SUP. |
| `results[].publication_date` | Timestamp of document publication in DD/MM/YYYY HH:mm:ss format. |
| `results[].url` | Direct API endpoint URL to retrieve the full document details. |

### Notes

- The grid parameter requires a 5-digit INSEE municipality code (e.g., '33063') or a department code (e.g., '50'); find these using [geoportail-urbanisme-gouv-fr/lookup-grid](lookup-grid.md).
- Results can be restricted to specific document categories by passing doc_type with values like 'PLU', 'PSMV', 'SUP', 'SCOT', or 'CC'.
- Pass the returned results[].id to [geoportail-urbanisme-gouv-fr/get-document](get-document.md) to access the underlying files and complete metadata.
- Result sets default to 20 items unless configured via the limit parameter.
- Data comes from Géoportail de l'Urbanisme and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geoportail-urbanisme-gouv-fr/search-documents.json`](../../../catalog/models/geoportail-urbanisme-gouv-fr/search-documents.json) · Store page: https://www.sandbase.ai/model/geoportail-urbanisme-gouv-fr/search-documents
