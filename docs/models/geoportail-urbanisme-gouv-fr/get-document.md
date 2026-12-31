# Géoportail de l'Urbanisme Document Details API: pricing, parameters and code examples

`geoportail-urbanisme-gouv-fr/get-document` · data API · Géoportail de l'Urbanisme · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/g-oportail-de-l-urbanisme.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geoportail-urbanisme-gouv-fr%2Fget-document#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting a specific PLU, PSMV, or SUP document's legal status and official PDF file download links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geoportail-urbanisme-gouv-fr%2Fget-document#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geoportail-urbanisme-gouv-fr%2Fget-document#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geoportail-urbanisme-gouv-fr/get-document", "id": "9ec81275462c4226fdeba75d8b0b8b40"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geoportail-urbanisme-gouv-fr/get-document', {'id': '9ec81275462c4226fdeba75d8b0b8b40'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geoportail-urbanisme-gouv-fr/get-document", {
  "id": "9ec81275462c4226fdeba75d8b0b8b40"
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
	result, err := c.Run(ctx, "geoportail-urbanisme-gouv-fr/get-document", sandbase.Params{
		"id": "9ec81275462c4226fdeba75d8b0b8b40",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geoportail-urbanisme-gouv-fr/get-document` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | GPU document identifier (32-character hex ID, e.g. '6755c72bbbb06df5fdb26bccd10b45bc').  |

## Details

Retrieve full metadata, bounding box, administrative grid, and downloadable PDF regulation files for a single GPU urban planning document by ID.

### When to use

Inspecting a specific PLU, PSMV, or SUP document's legal status and official PDF file download links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geoportail-urbanisme-gouv-fr/get-document" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "9ec81275462c4226fdeba75d8b0b8b40"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | GPU document identifier (32-character hex ID, e.g. '6755c72bbbb06df5fdb26bccd10b45bc'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "bbox": [
    -0.5504649
  ],
  "doc_type": "SUP",
  "effective_status": "EN_VIGUEUR",
  "files": [
    {
      "download_url": "https://www.geoportail-urbanisme.gouv.fr/api/document/9ec81275462c4226fdeba75d8b0b8b40/files/PM7_systeme-endiguement-Bordeaux-Nord_20241022_act.pdf",
      "name": "PM7_systeme-endiguement-Bordeaux-Nord_20241022_act.pdf"
    }
  ],
  "grid": {
    "grid_type": "municipality",
    "name": "33063",
    "title": "BORDEAUX"
  },
  "id": "9ec81275462c4226fdeba75d8b0b8b40",
  "legal_status": "APPROVED",
  "name": "243300316_SUP_33063_PM7",
  "original_name": "243300316_PM7_33063_20250717",
  "publication_date": "03/10/2025 09:17:07",
  "status": "document.production",
  "sup_category": {
    "fiche_url": "https://www.geoportail-urbanisme.gouv.fr/image/fiche_SUP_PM7.pdf",
    "label": "Servitudes relatives aux ouvrages ou infrastructures permettant de prévenir les inondations ou les submersions",
    "name": "PM7",
    "short_label": "Prévention des inondations et submersions"
  },
  "title": "Servitude d'Utilité Publique (SUP) de la catégorie PM7 - BORDEAUX - 243300316",
  "update_date": "03/10/2025 09:17:07",
  "upload_date": "02/10/2025 15:46:55",
  "url": "https://www.geoportail-urbanisme.gouv.fr/api/document/9ec81275462c4226fdeba75d8b0b8b40/details"
}
```

### Notes

- Data comes from Géoportail de l'Urbanisme and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geoportail-urbanisme-gouv-fr/get-document.json`](../../../catalog/models/geoportail-urbanisme-gouv-fr/get-document.json) · Store page: https://www.sandbase.ai/model/geoportail-urbanisme-gouv-fr/get-document
