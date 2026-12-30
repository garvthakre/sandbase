# SAT Mexico Offices API: pricing, parameters and code examples

`sat-gob-mx/offices` · data API · SAT Mexico · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sat-mexico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sat-gob-mx%2Foffices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up SAT service office addresses, coordinates, and facility details across Mexico. Filter directory results by Mexican state code and module type.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Foffices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sat-gob-mx%2Foffices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sat-gob-mx/offices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sat-gob-mx/offices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sat-gob-mx/offices", {});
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
	result, err := c.Run(ctx, "sat-gob-mx/offices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sat-gob-mx/offices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `state` | string |  | Source state code, e.g. `colima`. Pattern: ^[a-z][a-z_]{1,40}$.  |
| `module_type` | string |  | Module type.  |

## Details

This API returns the official directory of Mexico's Tax Administration Service (SAT) service offices, including addresses, geographic coordinates, module types, and state identifiers. Requests can be filtered by specific Mexican state codes and module classifications, or sent empty to retrieve the full directory.

### Use cases

- Plotting SAT service offices on a map to display the nearest tax assistance locations to users.
- Validating physical office locations for taxpayer in-person appointment scheduling.
- Filtering SAT administrative facilities (ADSC) versus smaller tax service modules (MST) within a specific state.
- Directing taxpayers to regional offices handling paperwork discovered through the [sat-gob-mx/tramite](tramite.md) endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sat-gob-mx/offices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `module_type` | string | No | Module type. |
| `state` | string | No | Source state code, e.g. `colima`. Pattern: ^[a-z][a-z_]{1,40}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 175,
  "country": "MX",
  "language": "es",
  "module_type": null,
  "observed_at_ms": 1798473528708,
  "offices": [
    {
      "address": "Blvd. Miguel de la Madrid Hurtado núm. 426, Edificio Torre Puerto, colonia Fondeport, 28219, Manzanillo, Colima.",
      "id": "37",
      "latitude": 19.08080969,
      "longitude": -104.2884983,
      "module_type": "MST",
      "name": "MST Manzanillo",
      "state_code": "colima",
      "state_name": "Colima"
    }
  ],
  "source_url": "https://www.sat.gob.mx/public/data/directorio/3110AGSCDN.json",
  "state": null,
  "total": 175
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of office objects returned in the current response. |
| `total` | The total number of offices matching the query criteria. |
| `observed_at_ms` | Unix timestamp in milliseconds when the directory data was observed or generated. |
| `offices[].id` | Unique string identifier assigned to the SAT office. |
| `offices[].name` | Full official name of the SAT office or service module. |
| `offices[].module_type` | Classification code of the facility, such as ADSC, MST, or SARE. |
| `offices[].address` | Complete street address, including interior details, neighborhood, postal code, and municipality. |
| `offices[].latitude` | Geographic latitude coordinate in decimal degrees. |
| `offices[].longitude` | Geographic longitude coordinate in decimal degrees. |
| `offices[].state_code` | Lowercase snake_case state identifier matching the state request filter. |

### Notes

- The state filter requires lowercase snake_case formatting matching the source codes, such as `colima`, `estado_de_mexico`, or `baja_california`.
- The `module_type` filter accepts standard SAT office designations, including `ADSC` (Administraciones Desconcentradas) and `MST` (Módulos de Servicios Tributarios).
- Sending an empty request body `{}` returns all nationwide offices without filtering.
- Data comes from SAT Mexico and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sat-gob-mx/offices.json`](../../../catalog/models/sat-gob-mx/offices.json) · Store page: https://www.sandbase.ai/model/sat-gob-mx/offices
