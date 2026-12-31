# gob.mx Tramite Details API: pricing, parameters and code examples

`gob-mx/get-tramite` · data API · gob.mx · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gob-mx.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gob-mx%2Fget-tramite#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have a trámite homoclave such as IMSS-02-001 or CONAGUA-01-001 (printed on official forms and in gob.mx trámite links).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Fget-tramite#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gob-mx%2Fget-tramite#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gob-mx/get-tramite", "homoclave": "IMSS-02-001"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gob-mx/get-tramite', {'homoclave': 'IMSS-02-001'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gob-mx/get-tramite", {
  "homoclave": "IMSS-02-001"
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
	result, err := c.Run(ctx, "gob-mx/get-tramite", sandbase.Params{
		"homoclave": "IMSS-02-001",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gob-mx/get-tramite` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `homoclave` | string | yes | Trámite key, for example `IMSS-02-001`; upper-cased before the request. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]*$.  |

## Details

This API retrieves a government procedure (trámite) sheet from the official Mexican portal gob.mx. It requires a valid homoclave identifier, such as IMSS-02-001, to return details including requirements, responsible agencies, costs, and execution steps. The response breaks down procedure metadata alongside structured guidance sections.

### Use cases

- Displaying formal requirements and steps for citizen procedures inside compliance or legal tech applications.
- Verifying costs, response times, and application channels for regulatory filings.
- Auditing official government workflows across federal dependencies such as IMSS or CONAGUA.
- Extracting direct links to digital portals where online procedures are completed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gob-mx/get-tramite" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"homoclave": "IMSS-02-001"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `homoclave` | string | Yes | Trámite key, for example `IMSS-02-001`; upper-cased before the request. Pattern: ^[A-Za-z0-9][A-Za-z0-9-]*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "administrative_unit": "Coordinación de Afiliación",
  "channels": [
    "En línea"
  ],
  "cost": "Gratuito",
  "dependency": "Instituto Mexicano del Seguro Social",
  "description": "Este trámite te permite registrarte ante el Instituto Mexicano del Seguro Social (IMSS) para cumplir con tus obligaciones patronales.",
  "homoclave": "IMSS-02-001",
  "level": "Federal",
  "name": "Registro patronal e inscripción en el seguro de riesgos ante el IMSS o reanudación de actividades",
  "observed_at_ms": 1798473420825,
  "response_time": "Inmediato",
  "sections": [
    {
      "heading": "¿A quién va dirigido este trámite?",
      "items": [
        "Personas físicas y morales"
      ]
    }
  ],
  "url": "https://www.gob.mx/public/tramites/detalleTramite.xhtml?homoclave=IMSS-02-001",
  "validity": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `homoclave` | Official unique code for the procedure (for example, IMSS-02-001). |
| `name` | Full title of the procedure as registered on gob.mx. |
| `dependency` | Name of the government ministry or public institution responsible for the procedure. |
| `administrative_unit` | Specific internal office or department managing the filing. |
| `channels[]` | Available methods to complete the procedure, such as online or in-person. |
| `cost` | Fee required to complete the procedure, or 'Gratuito' if there is no charge. |
| `response_time` | Standard processing turnaround time stated by the agency, such as 'Inmediato'. |
| `sections[].heading` | Title of an information section, such as target audience, requirements, or steps. |
| `sections[].items[]` | Individual text points, URLs, or required documents listed under the section heading. |
| `observed_at_ms` | Timestamp when the procedure sheet was retrieved, measured in milliseconds since Unix epoch. |

### Notes

- Input homoclaves are automatically converted to uppercase and must match the pattern `^[A-Za-z0-9][A-Za-z0-9-]*$`.
- If the homoclave is invalid or retired by the portal, the API returns a not_found error.
- Use [gob-mx/list-agencies](list-agencies.md) to look up the government dependencies associated with these procedures.
- Data comes from gob.mx and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gob-mx/get-tramite.json`](../../../catalog/models/gob-mx/get-tramite.json) · Store page: https://www.sandbase.ai/model/gob-mx/get-tramite
