# SAT Mexico Regimen API: pricing, parameters and code examples

`sat-gob-mx/regimen` · data API · SAT Mexico · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sat-mexico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sat-gob-mx%2Fregimen#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the official obligations and requirements for a regime such as RESICO, actividades empresariales y profesionales or general de ley personas morales.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Fregimen#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Fregimen#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sat-gob-mx/regimen", "entity": "RPFAE612"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sat-gob-mx/regimen', {'entity': 'RPFAE612'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sat-gob-mx/regimen", {
  "entity": "RPFAE612"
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
	result, err := c.Run(ctx, "sat-gob-mx/regimen", sandbase.Params{
		"entity": "RPFAE612",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sat-gob-mx/regimen` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Portal URL such as https://www.sat.gob.mx/portal/public/personas-fisicas/pf-actividades-empresariales-y-profesionales. Pattern:…  |
| `slug` | string |  | Portal page slug (the `uri` the portal and GraphQL use), e.g. `complemento-recepcion-de-pagos`. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `entity` | string |  | CMS entity code naming the static JSON file, e.g. `3040AGRCRP` or `RPFAE612`. Returned by search, list_* and detail functions. Pattern: ^[A-Z0-9]{4,40}$.  |

## Details

This API retrieves detailed tax regime documentation from Mexico's SAT (Servicio de Administración Tributaria). It returns information including regime descriptions, tax benefits, obligations, and reference links. Queries can be made using a CMS entity code, a URL slug, or a direct portal URL.

### Use cases

- Display tax obligations and filing cycles for individuals under specific regimes like RESICO.
- Automate onboarding checklists with links for RFC registration, e.firma, and Buzón Tributario setup.
- Validate permissible expense deductions and benefits across distinct Mexican tax categories.
- Cross-reference regime codes and taxpayer types inside accounting or tax preparation software.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sat-gob-mx/regimen" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"entity": "RPFAE612"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity` | string | No | CMS entity code naming the static JSON file, e.g. `3040AGRCRP` or `RPFAE612`. Returned by search, list_* and detail functions. Pattern: ^[A-Z0-9]{4,40}$. |
| `slug` | string | No | Portal page slug (the `uri` the portal and GraphQL use), e.g. `complemento-recepcion-de-pagos`. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `url` | string | No | Portal URL such as https://www.sat.gob.mx/portal/public/personas-fisicas/pf-actividades-empresariales-y-profesionales. Pattern: ^https?://(www\.)?sat\.gob\.mx/portal/public/personas-(fisicas/morales)/[a-z0-9-]+/?([?#].*)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "benefits": "Puedes obtener un saldo a favor, si presentas tus deducciones personales en tu declaración anual. Los gastos mensuales deducibles a los que aplica son todo l...",
  "country": "MX",
  "entity": "RPFAE612",
  "id": "1",
  "information": "El monto total de las deducciones personales (excepto gastos médicos por incapacidad y discapacidad, aportaciones voluntarias y aportaciones complementarias ...",
  "language": "es",
  "obligations": [
    {
      "content": "Requisitos:\n- Solicita una cita (https://citas.sat.gob.mx/) en la oficina del SAT de tu preferencia.\n- Selecciona Inscripción en el RFC de personas físicas.\n...",
      "id": "1"
    }
  ],
  "observed_at_ms": 1798476775376,
  "published": true,
  "regimen_name": "Personas Físicas con Actividades Empresariales y Profesionales",
  "slug": "pf-actividades-empresariales-y-profesionales",
  "source_url": "https://www.sat.gob.mx/public/data/regimen/RPFAE612.json",
  "summary": "Para personas que realizan actividades profesionales, comerciales, industriales, de autotransporte, agrícolas, ganaderas, pesqueras o silvícolas, sin importa...",
  "taxpayer_key": "003",
  "taxpayer_type": "personas-fisicas",
  "title": "Régimen de Actividades Empresariales y Servicios Profesionales",
  "url": "https://www.sat.gob.mx/portal/public/personas-fisicas/pf-actividades-empresariales-y-profesionales"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entity` | CMS entity identifier for the tax regime, such as RPFAE612. |
| `title` | Official title of the tax regime page as published on the portal. |
| `taxpayer_type` | Classification of taxpayer eligibility, such as personas-fisicas or personas-morales. |
| `taxpayer_key` | Numeric or internal key assigned to the taxpayer classification. |
| `summary` | Brief overview outlining who falls under the tax regime. |
| `benefits` | Text describing available deductions and tax advantages for the regime. |
| `obligations[].content` | Text and markdown links detailing a specific requirement or step in the compliance cycle. |
| `observed_at_ms` | Timestamp in milliseconds since the Unix epoch indicating when the record was observed. |
| `url` | Full canonical URL of the regime's public page on the SAT portal. |

### Notes

- Provide at least one lookup parameter in the request: `entity` (e.g., `RPFAE612`), `slug`, or `url`.
- Entity identifiers and slugs can be obtained in bulk using [sat-gob-mx/list-regimenes](list-regimenes.md) or via [sat-gob-mx/search](search.md).
- The `obligations` array contains plain-text instructions with embedded URLs for necessary procedures and appointments.
- Data comes from SAT Mexico and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sat-gob-mx/regimen.json`](../../../catalog/models/sat-gob-mx/regimen.json) · Store page: https://www.sandbase.ai/model/sat-gob-mx/regimen
