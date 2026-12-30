# SAT Mexico Normatividad API: pricing, parameters and code examples

`sat-gob-mx/normatividad` · data API · SAT Mexico · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sat-mexico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sat-gob-mx%2Fnormatividad#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find Mexican tax and trade regulatory documents, resolutions, and annexes from SAT by required fiscal year, with optional section and category filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Fnormatividad#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Fnormatividad#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sat-gob-mx/normatividad", "year": 2023}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sat-gob-mx/normatividad', {'year': 2023})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sat-gob-mx/normatividad", {
  "year": 2023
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
	result, err := c.Run(ctx, "sat-gob-mx/normatividad", sandbase.Params{
		"year": 2023,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sat-gob-mx/normatividad` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | Fiscal year of the normatividad page (2023-2026 published at recording).  |
| `section` | string |  | Section.  |
| `category` | string |  | resolucion: the resolution and its modifications; anexos; anticipadas: versiones anticipadas; compiladas: compiled texts.  |

## Details

This API returns official Mexican regulatory tax and trade documents published by SAT, including resolutions, modifications, annexes, and draft releases. It accepts a required fiscal year and optional filters for regulatory section and document category.

### Use cases

- Retrieve direct PDF links to annual RMF annexes such as Anexo 1-A and Anexo 20.
- Track mid-year modifications to General Foreign Trade Rules (RGCE) for a specific fiscal year.
- Access advance drafts (versiones anticipadas) of upcoming tax resolution amendments.
- Verify official publication dates for administrative facility resolutions (RFA).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sat-gob-mx/normatividad" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"year": 2023}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | resolucion: the resolution and its modifications; anexos; anticipadas: versiones anticipadas; compiladas: compiled texts. |
| `section` | string | No | Section. |
| `year` | number | Yes | Fiscal year of the normatividad page (2023-2026 published at recording). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 184,
  "country": "MX",
  "documents": [
    {
      "category": "resolucion",
      "note": "publicado el 27 de diciembre de 2022",
      "published": "2022-12-27",
      "section": "rmf",
      "title": "Resolución Miscelánea Fiscal para 2023",
      "url": "https://www.sat.gob.mx/minisitio/NormatividadRMFyRGCE/documentos/rmf/rmf/RMF_2023-27122022.pdf"
    }
  ],
  "language": "es",
  "observed_at_ms": 1798473527323,
  "section": null,
  "source_url": "https://www.sat.gob.mx/minisitio/NormatividadRMFyRGCE/normatividad_rmf_rgce2023.html",
  "total": 184,
  "year": 2023
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of documents returned in the response. |
| `documents[].category` | Document category, such as resolucion, anexos, anticipadas, or compiladas. |
| `documents[].published` | Official publication date formatted as YYYY-MM-DD. |
| `documents[].section` | Regulatory section code, such as rmf, rgce, or rfa. |
| `documents[].title` | Full title of the resolution, modification, or annex. |
| `documents[].url` | Direct URL to download the official PDF document. |
| `observed_at_ms` | Unix timestamp in milliseconds when the catalog snapshot was recorded. |
| `year` | Fiscal year applied to the search. |

### Notes

- The `section` filter accepts `rmf` (Resolución Miscelánea Fiscal), `rgce` (Reglas Generales de Comercio Exterior), and `rfa` (Resolución de Facilidades Administrativas).
- The `category` filter accepts `resolucion`, `anexos`, `anticipadas`, and `compiladas`; omitting it returns all categories for that year.
- To look up related administrative procedures referenced in Anexo 1-A, query [sat-gob-mx/list-tramites](list-tramites.md).
- Data comes from SAT Mexico and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sat-gob-mx/normatividad.json`](../../../catalog/models/sat-gob-mx/normatividad.json) · Store page: https://www.sandbase.ai/model/sat-gob-mx/normatividad
