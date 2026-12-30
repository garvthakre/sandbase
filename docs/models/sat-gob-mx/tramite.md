# SAT Mexico Tramite API: pricing, parameters and code examples

`sat-gob-mx/tramite` · data API · SAT Mexico · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sat-mexico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sat-gob-mx%2Ftramite#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the official requirements and legal basis for a procedure such as factura electronica, complemento de recepcion de pagos or CFDI cancellation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Ftramite#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Ftramite#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sat-gob-mx/tramite", "slug": "complemento-recepcion-de-pagos"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sat-gob-mx/tramite', {'slug': 'complemento-recepcion-de-pagos'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sat-gob-mx/tramite", {
  "slug": "complemento-recepcion-de-pagos"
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
	result, err := c.Run(ctx, "sat-gob-mx/tramite", sandbase.Params{
		"slug": "complemento-recepcion-de-pagos",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sat-gob-mx/tramite` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Portal URL such as https://www.sat.gob.mx/portal/public/tramites/factura-electronica. Pattern: ^https?://(www\.)?sat\.gob\.mx/portal/public/tramites/[a-z0-9-]+/?([?#].*)?$.  |
| `slug` | string |  | Portal page slug (the `uri` the portal and GraphQL use), e.g. `complemento-recepcion-de-pagos`. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `entity` | string |  | CMS entity code naming the static JSON file, e.g. `3040AGRCRP` or `RPFAE612`. Returned by search, list_* and detail functions. Pattern: ^[A-Z0-9]{4,40}$.  |

## Details

This API retrieves detailed official documentation, operational guidelines, and legal frameworks for a specific Mexican Tax Administration Service (SAT) procedure. It accepts a portal page slug, CMS entity code, or full portal URL as an identifier. The returned payload includes plain-text procedural summaries, legal articles, and step-by-step process requirements.

### Use cases

- Extract official legal basis references (such as CFF articles and RMF rules) for tax compliance audits.
- Display prerequisite documentation and filing steps directly inside accounting and tax filing software.
- Verify operational rules and requirements for CFDI complementos and electronic invoice cancellations.
- Track procedural guidelines and updates for tax registration and administrative formalities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sat-gob-mx/tramite" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "complemento-recepcion-de-pagos"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity` | string | No | CMS entity code naming the static JSON file, e.g. `3040AGRCRP` or `RPFAE612`. Returned by search, list_* and detail functions. Pattern: ^[A-Z0-9]{4,40}$. |
| `slug` | string | No | Portal page slug (the `uri` the portal and GraphQL use), e.g. `complemento-recepcion-de-pagos`. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `url` | string | No | Portal URL such as https://www.sat.gob.mx/portal/public/tramites/factura-electronica. Pattern: ^https?://(www\.)?sat\.gob\.mx/portal/public/tramites/[a-z0-9-]+/?([?#].*)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "MX",
  "entity": "3040AGRCRP",
  "id": "15",
  "information": "Consideraciones:\n- Los documentos relacionados deben ser de ingreso y contener la clave 99 (Por definir) en el campo forma de pago y para método de pago se d...",
  "language": "es",
  "legal_basis": "- Código Fiscal de la Federación\n- Artículos 29 y 29-A.\n- Resolución Miscelánea Fiscal vigente\n- Regla 2.7.1.32",
  "observed_at_ms": 1798476780465,
  "page_type": "TRSTA001",
  "processes": [
    {
      "id": "65",
      "information": "Requisitos:\n- Folio fiscal (UUID) del CFDI original de la operación.\n- Información del pago recibido, como la fecha de pago, el método de pago utilizado (tra...",
      "modalities": [],
      "title": "Incorpora el complemento"
    }
  ],
  "published": true,
  "slug": "complemento-recepcion-de-pagos",
  "source_url": "https://www.sat.gob.mx/public/data/tramites/3040AGRCRP.json",
  "summary": "Complemento para el Comprobante Fiscal Digital por Internet (CFDI) para registrar información sobre la recepción de pagos. El emisor de este complemento para...",
  "title": "Complemento Recepción de pagos",
  "url": "https://www.sat.gob.mx/portal/public/tramites/complemento-recepcion-de-pagos"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `entity` | CMS entity code identifier associated with the procedure, matching the pattern `^[A-Z0-9]{4,40}$`. |
| `summary` | A brief overview outlining the scope, purpose, and affected taxpayers for the procedure. |
| `information` | General procedural rules, validations, and administrative considerations formatted as plain text. |
| `legal_basis` | Citations of applicable laws, fiscal codes (CFF, LISR, LIVA), and annual tax resolution (RMF) rules. |
| `processes[].id` | Unique numeric string identifier for a specific stage or step block in the procedure. |
| `processes[].title` | Title describing the process stage, requirement group, or implementation step. |
| `processes[].information` | Specific instructions, prerequisites, or technical details required to complete that process stage. |
| `processes[].modalities` | List of distinct submission channels or variant conditions available for that process stage. |
| `observed_at_ms` | Epoch timestamp in milliseconds indicating when the procedure data was captured. |
| `source_url` | The SAT portal URL for the underlying raw JSON data file. |

### Notes

- Requests require one lookup parameter: `entity` code, portal `slug`, or the full SAT `url`.
- Procedure identifiers and slugs can be discovered using [sat-gob-mx/list-tramites](list-tramites.md) or [sat-gob-mx/search](search.md).
- HTML elements from the official portal are converted to clean plain text while maintaining inline link targets.
- The `modalities` array will be empty when a process step does not branch into alternative filing options.
- Data comes from SAT Mexico and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sat-gob-mx/tramite.json`](../../../catalog/models/sat-gob-mx/tramite.json) · Store page: https://www.sandbase.ai/model/sat-gob-mx/tramite
