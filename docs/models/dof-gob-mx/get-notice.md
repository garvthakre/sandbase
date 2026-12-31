# Diario Oficial de la Federacion Notice Text API: pricing, parameters and code examples

`dof-gob-mx/get-notice` · data API · Diario Oficial de la Federacion · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/diario-oficial-de-la-federacion.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dof-gob-mx%2Fget-notice#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Reading the full official text of a Mexican federal decree, resolution, or agency notice identified from the DOF daily summary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dof-gob-mx%2Fget-notice#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dof-gob-mx%2Fget-notice#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dof-gob-mx/get-notice", "codigo": "5807401"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dof-gob-mx/get-notice', {'codigo': '5807401'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dof-gob-mx/get-notice", {
  "codigo": "5807401"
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
	result, err := c.Run(ctx, "dof-gob-mx/get-notice", sandbase.Params{
		"codigo": "5807401",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dof-gob-mx/get-notice` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `fecha` | string |  | Optional publication date in DD/MM/YYYY format (e.g. 11/12/2026).  |
| `codigo` | string | yes | Numeric DOF notice codigo (e.g. 5807401) or full nota_detalle.php URL.  |

## Details

This API retrieves the full title, body text, and portal URL for a specific notice, resolution, or decree published in the Diario Oficial de la Federación (DOF). It requires a numeric notice identifier or complete DOF URL, and optionally accepts a publication date. Use this endpoint to access complete legal texts after identifying relevant entries from daily listings.

### Use cases

- Ingesting the full text of Mexican presidential decrees and administrative reforms into legal databases.
- Fetching the complete wording of agency notices and official circulars identified through daily monitoring.
- Archiving official federal publications for corporate governance and regulatory compliance workflows.
- Building full-text search indices for federal notices and government agency address changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dof-gob-mx/get-notice" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"codigo": "5807401"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `codigo` | string | Yes | Numeric DOF notice codigo (e.g. 5807401) or full nota_detalle.php URL. |
| `fecha` | string | No | Optional publication date in DD/MM/YYYY format (e.g. 11/12/2026). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "codigo": "5807401",
  "content": "AVISO por el que se da a conocer el domicilio oficial de las oficinas de las Unidades Administrativas adscritas a la Subsecretaría de Construcción de Paz, Pa...",
  "fecha": null,
  "title": "AVISO por el que se da a conocer el domicilio oficial de las oficinas de las Unidades Administrativas adscritas a la Subsecretaría de Construcción de Paz, Pa...",
  "url": "https://dof.gob.mx/nota_detalle.php?codigo=5807401"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `codigo` | The numeric identifier assigned to the specific notice in the DOF portal. |
| `content` | The full published body text of the notice or decree. |
| `fecha` | The publication date associated with the notice in DD/MM/YYYY format, or null if not returned. |
| `title` | The official headline or summary title of the notice. |
| `url` | The direct URL to the official publication page on dof.gob.mx. |

### Notes

- The `codigo` parameter accepts either a raw numeric notice ID such as `5807401` or a full `nota_detalle.php` URL.
- Notice codes can be discovered by querying [dof-gob-mx/list-daily-summary](list-daily-summary.md).
- When `fecha` is not specified in the request or parsed from the notice, the field returns `null`.
- Data comes from Diario Oficial de la Federacion and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dof-gob-mx/get-notice.json`](../../../catalog/models/dof-gob-mx/get-notice.json) · Store page: https://www.sandbase.ai/model/dof-gob-mx/get-notice
