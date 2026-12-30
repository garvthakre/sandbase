# Diario Oficial de la Federacion List Daily Summary API: pricing, parameters and code examples

`dof-gob-mx/list-daily-summary` · data API · Diario Oficial de la Federacion · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/diario-oficial-de-la-federacion.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dof-gob-mx%2Flist-daily-summary#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking newly published Mexican federal decrees, resolutions, and agency notices in today's DOF edition.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dof-gob-mx%2Flist-daily-summary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dof-gob-mx%2Flist-daily-summary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dof-gob-mx/list-daily-summary"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dof-gob-mx/list-daily-summary', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dof-gob-mx/list-daily-summary", {});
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
	result, err := c.Run(ctx, "dof-gob-mx/list-daily-summary", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dof-gob-mx/list-daily-summary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum notices to return (1-200).  |
| `query` | string |  | Optional case-insensitive keyword filter across agency title and summary.  |
| `agency` | string |  | Optional case-insensitive substring filter on the publishing agency (e.g. GOBERNACION, HACIENDA).  |

## Details

This API retrieves notices, decrees, and publications listed in the current daily edition of Mexico's Diario Oficial de la Federación (DOF). It accepts optional filters for agency name, text search, and result count limits. Each record includes the publication summary, issuing authority, unique notice ID, date, and link.

### Use cases

- Monitoring daily presidential decrees and expropriation orders published by the Mexican federal government.
- Filtering today's DOF publications by specific federal secretariats like Gobernación or Hacienda.
- Tracking new regulatory notices matching specific keywords across agency titles and summaries.
- Extracting official notice codes to look up full legal texts in downstream systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dof-gob-mx/list-daily-summary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agency` | string | No | Optional case-insensitive substring filter on the publishing agency (e.g. GOBERNACION, HACIENDA). |
| `limit` | number | No | Maximum notices to return (1-200). |
| `query` | string | No | Optional case-insensitive keyword filter across agency title and summary. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "agency": "PODER EJECUTIVO PRESIDENCIA DE LA REPUBLICA",
      "codigo": "5809017",
      "fecha": "28/12/2026",
      "published_at": null,
      "summary": "Decreto por el que se expropia por causa de utilidad pública la superficie de 00-21-87 hectáreas del ejido \"Villa de Guadalupe\", municipio de Champotón, esta...",
      "url": "https://dof.gob.mx/nota_detalle.php?codigo=5809017&fecha=28/12/2026"
    }
  ],
  "total": 39
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of publication records published in the current daily summary. |
| `items[].agency` | Name of the government branch, ministry, or agency that issued the notice. |
| `items[].codigo` | Unique numeric identifier for the notice in the DOF system. |
| `items[].fecha` | Publication date of the DOF edition in DD/MM/YYYY format. |
| `items[].published_at` | Publication timestamp, or null if not provided in the daily feed. |
| `items[].summary` | Short title or excerpt summarizing the contents of the official notice. |
| `items[].url` | Direct URL to view the complete publication on the official DOF website. |
| `total` | Total number of notices returned for the requested criteria. |

### Notes

- The `limit` parameter accepts values between 1 and 200.
- The `agency` and `query` parameters perform case-insensitive substring matches across titles and summaries.
- To retrieve the complete text of an entry, pass the `codigo` value to [dof-gob-mx/get-notice](get-notice.md).
- Data comes from Diario Oficial de la Federacion and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dof-gob-mx/list-daily-summary.json`](../../../catalog/models/dof-gob-mx/list-daily-summary.json) · Store page: https://www.sandbase.ai/model/dof-gob-mx/list-daily-summary
