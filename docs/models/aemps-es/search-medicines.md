# AEMPS Search Medicines API: pricing, parameters and code examples

`aemps-es/search-medicines` · data API · AEMPS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aemps.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aemps-es%2Fsearch-medicines#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Searching Spanish authorized medicines, registration numbers (nregistro), marketing authorization holders, prescription status, and leaflet links in CIMA.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aemps-es%2Fsearch-medicines#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aemps-es%2Fsearch-medicines#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aemps-es/search-medicines"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aemps-es/search-medicines', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aemps-es/search-medicines", {});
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
	result, err := c.Run(ctx, "aemps-es/search-medicines", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aemps-es/search-medicines` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `limit` | number |  | Maximum number of medicines to return (default 10).  |
| `query` | string |  | Medicine name search query (e.g. 'ibuprofeno', 'paracetamol').  |
| `active_ingredient` | string |  | Optional active ingredient filter (CIMA practiv1 parameter).  |
| `commercialized_only` | boolean |  | If true, filter to currently commercialized medicines.  |

## Details

This API searches authorized medicinal products in Spain from the AEMPS CIMA database. It accepts query filters including medicine brand names, active ingredient names, and commercial status. Responses return paginated lists of matching medicines with registration numbers, marketing authorization holders, prescription requirements, and direct links to official leaflets and technical sheets.

### Use cases

- Checking whether a specific drug requires a prescription or is available over the counter in Spain.
- Looking up the Spanish registration number (nregistro) for an authorized medicine to fetch detailed data.
- Retrieving direct URLs to official patient information leaflets and summary of product characteristics (SmPC) PDFs.
- Finding commercialized generic alternatives formulated with a specific active ingredient.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aemps-es/search-medicines" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `active_ingredient` | string | No | Optional active ingredient filter (CIMA practiv1 parameter). |
| `commercialized_only` | boolean | No | If true, filter to currently commercialized medicines. |
| `limit` | number | No | Maximum number of medicines to return (default 10). |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | No | Medicine name search query (e.g. 'ibuprofeno', 'paracetamol'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "commercialized": true,
      "detail_url": "https://cima.aemps.es/cima/publico/detalle.html?nregistro=42991",
      "generic": false,
      "lab_holder": "Laboratorio Stada S.L.",
      "leaflet_pdf_url": "https://cima.aemps.es/cima/pdfs/p/42991/P_42991.pdf",
      "name": "A.A.S. 100 mg COMPRIMIDOS",
      "nregistro": "42991",
      "prescription_condition": "Medicamento Sujeto A Prescripción Médica. Tratamiento De Larga Duración",
      "prescription_required": true,
      "supply_issues": false,
      "technical_sheet_pdf_url": "https://cima.aemps.es/cima/pdfs/ft/42991/FT_42991.pdf"
    }
  ],
  "page": 1,
  "total": 25601
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].nregistro` | Official Spanish national registration number assigned to the medicine by AEMPS. |
| `items[].name` | Full registered trade name, dosage, and pharmaceutical form of the medicine. |
| `items[].lab_holder` | Name of the pharmaceutical laboratory or marketing authorization holder. |
| `items[].commercialized` | Boolean indicating whether the medicine is currently marketed and commercially available. |
| `items[].generic` | Boolean indicating whether the medicine is classified as an authorized generic (EFG). |
| `items[].prescription_required` | Boolean indicating whether dispensing this medicine requires a medical prescription. |
| `items[].leaflet_pdf_url` | Direct URL to the official patient information leaflet (prospecto) PDF on CIMA. |
| `items[].technical_sheet_pdf_url` | Direct URL to the official technical summary of product characteristics (ficha técnica) PDF. |
| `page` | Current 1-based page number returned in the response. |
| `total` | Total count of authorized medicines matching the query criteria. |

### Notes

- Results are paginated using the 1-based `page` parameter alongside the `limit` parameter, which defaults to 10 items.
- You can filter specifically for active products using `commercialized_only: true` or filter by active substance using `active_ingredient`.
- Use the returned `items[].nregistro` values with [aemps-es/get-medicine](get-medicine.md) to look up comprehensive technical details for a specific drug.
- Data comes from AEMPS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aemps-es/search-medicines.json`](../../../catalog/models/aemps-es/search-medicines.json) · Store page: https://www.sandbase.ai/model/aemps-es/search-medicines
