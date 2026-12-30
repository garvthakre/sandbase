# SAT Mexico Material API: pricing, parameters and code examples

`sat-gob-mx/material` · data API · SAT Mexico · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sat-mexico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sat-gob-mx%2Fmaterial#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After `tramite`, `regimen`, `search` or a listing gives you an entity code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Fmaterial#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Fmaterial#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sat-gob-mx/material", "entity": "3040AGRCRP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sat-gob-mx/material', {'entity': '3040AGRCRP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sat-gob-mx/material", {
  "entity": "3040AGRCRP"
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
	result, err := c.Run(ctx, "sat-gob-mx/material", sandbase.Params{
		"entity": "3040AGRCRP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sat-gob-mx/material` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum items per block.  |
| `entity` | string | yes | CMS entity code naming the static JSON file, e.g. `3040AGRCRP` or `RPFAE612`. Returned by search, list_* and detail functions. Pattern: ^[A-Z0-9]{4,40}$.  |
| `section` | string |  | Return only this block; all four when omitted.  |

## Details

This API retrieves help material associated with a Mexico SAT procedure (trámite) or tax regime (régimen). It returns lists of frequently asked questions, downloadable guides or decrees, related content links, and video tutorial URLs. Requests require an entity CMS code and optionally accept section filters and list length limits.

### Use cases

- Displaying official SAT FAQs alongside procedural tax guides in accounting applications.
- Extracting official PDF document URLs for filing requirements and tax decree references.
- Embedding instructional YouTube tutorials into taxpayer onboarding workflows.
- Auditing the available support resources and related links for a specific tax regime.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sat-gob-mx/material" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"entity": "3040AGRCRP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity` | string | Yes | CMS entity code naming the static JSON file, e.g. `3040AGRCRP` or `RPFAE612`. Returned by search, list_* and detail functions. Pattern: ^[A-Z0-9]{4,40}$. |
| `limit` | number | No | Maximum items per block. |
| `section` | string | No | Return only this block; all four when omitted. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "MX",
  "counts": {
    "documents": 18,
    "faq": 3,
    "related": 1,
    "tutorials": 2
  },
  "documents": [
    {
      "id": "109",
      "title": "Complemento de recepción de pagos",
      "url": "https://www.sat.gob.mx/cs/Satellite?blobcol=urldata&blobkey=id&blobtable=MungoBlobs&blobwhere=1461176341009&ssbinary=true"
    }
  ],
  "entity": "3040AGRCRP",
  "faq": [
    {
      "answer": "La clave de método de pago que deben utilizar es “PUE Pago en una sola exhibición” contenida en el catálogo de c_MetodoPago del Anexo 20. Fundamento legal: A...",
      "id": "139",
      "question": "¿Cuál es la clave de método de pago que deben utilizar los integrantes del sistema financiero para la emisión de los CFDI que se emiten con la facilidad esta..."
    }
  ],
  "language": "es",
  "observed_at_ms": 1798473528078,
  "related": [
    {
      "id": "19",
      "slug": null,
      "title": "Anexo 20",
      "url": "http://omawww.sat.gob.mx/tramitesyservicios/Paginas/anexo_20.htm"
    }
  ],
  "source_url": "https://www.sat.gob.mx/public/data/material/MA3040AGRCRP.json",
  "tutorials": [
    {
      "id": "21",
      "title": "¿Cuándo es necesario usar complemento Carta Porte?",
      "url": "https://www.youtube.com/watch?v=jlsPGSVO8bs"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entity` | The SAT CMS identifier for the requested entity, such as a procedure or regime code. |
| `counts` | An object detailing the total number of items available across documents, faq, related links, and tutorials. |
| `documents[].url` | Direct download link for an official SAT document, decree, or PDF guide. |
| `faq[].question` | The text of the frequently asked question in Spanish. |
| `faq[].answer` | The official answer text explaining the requirement or legal foundation. |
| `related[].url` | External or internal web link pointing to related SAT pages or annexes. |
| `tutorials[].url` | Video URL, typically linking to an instructional YouTube video or embed. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data export was captured. |
| `source_url` | The source URL of the static JSON material export on the SAT domain. |

### Notes

- The `entity` parameter expects a 4- to 40-character uppercase alphanumeric string obtained from [sat-gob-mx/tramite](tramite.md), [sat-gob-mx/regimen](regimen.md), or [sat-gob-mx/search](search.md).
- Use the `section` parameter to isolate a single category (`faq`, `documents`, `related`, or `tutorials`) instead of returning all four.
- The `limit` parameter caps the number of elements returned within each block, but `counts` always reflects the total number of items available.
- Data comes from SAT Mexico and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sat-gob-mx/material.json`](../../../catalog/models/sat-gob-mx/material.json) · Store page: https://www.sandbase.ai/model/sat-gob-mx/material
