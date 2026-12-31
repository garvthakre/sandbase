# AEMPS Medicine Details API: pricing, parameters and code examples

`aemps-es/get-medicine` · data API · AEMPS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aemps.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aemps-es%2Fget-medicine#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving active ingredients, ATC classifications, presentations, administration routes, and official PDF/HTML documents for a specific AEMPS CIMA medicine.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aemps-es%2Fget-medicine#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aemps-es%2Fget-medicine#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aemps-es/get-medicine", "nregistro": "51347"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aemps-es/get-medicine', {'nregistro': '51347'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aemps-es/get-medicine", {
  "nregistro": "51347"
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
	result, err := c.Run(ctx, "aemps-es/get-medicine", sandbase.Params{
		"nregistro": "51347",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aemps-es/get-medicine` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `nregistro` | string | yes | CIMA registration number (e.g. '51347') or CIMA detail URL.  |

## Details

This API retrieves comprehensive regulatory and clinical details for an authorized human medicine registered with the Spanish Agency of Medicines and Medical Devices (AEMPS). It accepts either a numeric AEMPS registration number (`nregistro`) or a full CIMA detail URL as its input. The returned data includes active ingredients, ATC classification levels, commercial presentations, prescription rules, and official documentation links.

### Use cases

- Verify whether a specific medication requires a prescription under Spanish regulatory guidelines.
- Retrieve direct URLs to official patient information leaflets and technical datasheets in PDF or HTML format.
- Check commercialization status and active supply shortages across different package sizes and national codes (CN).
- Inspect the dosage, pharmaceutical form, and active ingredient breakdowns for a given medicine registration.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aemps-es/get-medicine" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"nregistro": "51347"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `nregistro` | string | Yes | CIMA registration number (e.g. '51347') or CIMA detail URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_ingredients": [
    {
      "amount": "400",
      "name": "ACETILSALICILICO ACIDO",
      "unit": "mg"
    }
  ],
  "active_ingredients_text": "ACETILSALICILICO ACIDO, ASCORBICO ACIDO",
  "administration_routes": [
    "VÍA ORAL"
  ],
  "atc_codes": [
    {
      "code": "N02B",
      "level": 3,
      "name": "OTROS ANALGESICOS Y ANTIPIRETICOS"
    }
  ],
  "biosimilar": false,
  "commercialized": true,
  "documents": [
    {
      "html_url": "https://cima.aemps.es/cima/dochtml/ft/51347/FT_51347.html",
      "kind": "technical_sheet",
      "pdf_url": "https://cima.aemps.es/cima/pdfs/ft/51347/FT_51347.pdf"
    }
  ],
  "dose": "400/240 mg/mg",
  "generic": false,
  "lab_holder": "Bayer Hispania S.L.",
  "lab_marketer": "Bayer Hispania S.L.",
  "name": "ASPIRINA C 400 mg/240 mg COMPRIMIDOS EFERVESCENTES",
  "nregistro": "51347",
  "orphan": false,
  "pharmaceutical_form": "COMPRIMIDO EFERVESCENTE",
  "prescription_condition": "Sin Receta",
  "prescription_required": false,
  "presentations": [
    {
      "cn": "712729",
      "commercialized": true,
      "name": "ASPIRINA C 400 mg/240 mg COMPRIMIDOS EFERVESCENTES , 10 comprimidos",
      "supply_issues": false
    }
  ],
  "supply_issues": false,
  "url": "https://cima.aemps.es/cima/publico/detalle.html?nregistro=51347"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `nregistro` | The official AEMPS CIMA medicine registration number as a string. |
| `name` | The authorized trade name and strength of the medicinal product. |
| `active_ingredients[].amount` | The numeric quantity of the active ingredient per dose unit. |
| `active_ingredients[].unit` | The unit of measurement for the ingredient quantity, such as 'mg'. |
| `atc_codes[].code` | The anatomical therapeutic chemical (ATC) classification code. |
| `documents[].pdf_url` | The direct URL to the official technical sheet or patient leaflet in PDF format. |
| `prescription_required` | A boolean indicating whether the medicine requires a medical prescription. |
| `presentations[].cn` | The national code ('Código Nacional') identifying the specific packaging presentation. |
| `presentations[].supply_issues` | A boolean indicating if there are active supply problems reported for this presentation. |
| `commercialized` | A boolean indicating if the medicine is currently marketed in Spain. |

### Notes

- The `nregistro` parameter accepts either the registration digits (such as '51347') or the full CIMA detail page URL.
- To find the registration number for a medicine by name or active substance, use the [aemps-es/search-medicines](search-medicines.md) API.
- Document objects differentiate content types using the `kind` field, returning values such as 'technical_sheet' or 'leaflet'.
- Data comes from AEMPS and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aemps-es/get-medicine.json`](../../../catalog/models/aemps-es/get-medicine.json) · Store page: https://www.sandbase.ai/model/aemps-es/get-medicine
