# Cámara de Diputados LeyesBiblio Law Reforms API: pricing, parameters and code examples

`diputados-gob-mx/law-reforms` · data API · Cámara de Diputados LeyesBiblio · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/c-mara-de-diputados-leyesbiblio.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=diputados-gob-mx%2Flaw-reforms#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Track the reform history of Mexican federal laws by LeyesBiblio code. Retrieve modifying decrees, original enactment dates, and consolidated text links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=diputados-gob-mx%2Flaw-reforms#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=diputados-gob-mx%2Flaw-reforms#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "diputados-gob-mx/law-reforms", "code": "LIVA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('diputados-gob-mx/law-reforms', {'code': 'LIVA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("diputados-gob-mx/law-reforms", {
  "code": "LIVA"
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
	result, err := c.Run(ctx, "diputados-gob-mx/law-reforms", sandbase.Params{
		"code": "LIVA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/diputados-gob-mx/law-reforms` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `code` | string | yes | LeyesBiblio law code as it appears in ref/<code>.htm (case-insensitive; `LIVA` and `liva` are the same). Pattern: ^[A-Za-z0-9_-]{1,40}$.  |

## Details

This API retrieves the complete reform history of a Mexican federal law identified by its LeyesBiblio code. It returns metadata for the law, links to the current consolidated texts, the original publication date, and an itemized list of all modifying decrees with download links.

### Use cases

- Track every historical amendment published in the Diario Oficial de la Federación for a specific Mexican law.
- Download official PDF and Word versions of individual reform decrees for legal research.
- Access the latest consolidated full-text document links for a specified law code.
- Verify the publication date and document image of a law's original enactment.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/diputados-gob-mx/law-reforms" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "LIVA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | Yes | LeyesBiblio law code as it appears in ref/<code>.htm (case-insensitive; `LIVA` and `liva` are the same). Pattern: ^[A-Za-z0-9_-]{1,40}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "liva",
  "current_text": {
    "doc_url": "https://www.diputados.gob.mx/LeyesBiblio/doc/LIVA.doc",
    "mobile_pdf_url": "https://www.diputados.gob.mx/LeyesBiblio/pdf_mov/Ley_del_Impuesto_al_Valor_Agregado.pdf",
    "pdf_url": "https://www.diputados.gob.mx/LeyesBiblio/pdf/LIVA.pdf"
  },
  "last_reform_date": "2021-11-12",
  "observed_at_ms": 1798437454776,
  "original": {
    "dof_date": "1978-12-29",
    "links": [
      {
        "label": "Imagen",
        "url": "https://www.diputados.gob.mx/LeyesBiblio/ref/liva/LIVA_orig_29dic78_ima.pdf"
      }
    ]
  },
  "reform_count": 48,
  "reforms": [
    {
      "decree_title": "DECRETO por el que se reforman, adicionan y derogan diversas disposiciones de la Ley del Impuesto sobre la Renta, de la Ley del Impuesto al Valor Agregado, d...",
      "doc_url": "https://www.diputados.gob.mx/LeyesBiblio/ref/liva/LIVA_ref47_12nov21.doc",
      "dof_date": "2021-11-12",
      "links": [
        {
          "label": "DOF 12-11-2021",
          "url": "https://www.diputados.gob.mx/LeyesBiblio/ref/liva/LIVA_ref47_12nov21.pdf"
        }
      ],
      "number": "47",
      "pdf_url": "https://www.diputados.gob.mx/LeyesBiblio/ref/liva/LIVA_ref47_12nov21.pdf"
    }
  ],
  "source_url": "https://www.diputados.gob.mx/LeyesBiblio/ref/liva.htm",
  "title": "Ley del Impuesto al Valor Agregado"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The normalized lowercase identifier for the law. |
| `title` | Official title of the law in Spanish. |
| `last_reform_date` | Publication date of the most recent reform decree in YYYY-MM-DD format. |
| `current_text.pdf_url` | Direct URL to download the current consolidated law text in PDF format. |
| `original.dof_date` | The original date of publication in the Diario Oficial de la Federación in YYYY-MM-DD format. |
| `reform_count` | Total count of reform decrees recorded for this law. |
| `reforms[].number` | Sequential index or identifier number of the reform decree. |
| `reforms[].dof_date` | Publication date of the specific reform decree in YYYY-MM-DD format. |
| `reforms[].decree_title` | Official descriptive title of the reform decree as published in the DOF. |
| `reforms[].pdf_url` | Direct download URL for the reform decree document in PDF format. |

### Notes

- The `code` parameter is case-insensitive, accepting values up to 40 characters matching `^[A-Za-z0-9_-]{1,40}$`.
- You can find valid law codes using the [diputados-gob-mx/list-laws](list-laws.md) endpoint.
- To read the current individual articles of a law instead of reform history, query [diputados-gob-mx/law-articles](law-articles.md).
- Data comes from Cámara de Diputados LeyesBiblio and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/diputados-gob-mx/law-reforms.json`](../../../catalog/models/diputados-gob-mx/law-reforms.json) · Store page: https://www.sandbase.ai/model/diputados-gob-mx/law-reforms
