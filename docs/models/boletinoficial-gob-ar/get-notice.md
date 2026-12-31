# Boletín Oficial de la Notice Details API: pricing, parameters and code examples

`boletinoficial-gob-ar/get-notice` · data API · Boletín Oficial de la · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bolet-n-oficial-de-la.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boletinoficial-gob-ar%2Fget-notice#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full official text, issuing organism, resolution title, and code of a specific Boletín Oficial notice URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boletinoficial-gob-ar%2Fget-notice#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boletinoficial-gob-ar%2Fget-notice#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boletinoficial-gob-ar/get-notice", "url": "https://www.boletinoficial.gob.ar/detalleAviso/primera/352009/20261218"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boletinoficial-gob-ar/get-notice', {'url': 'https://www.boletinoficial.gob.ar/detalleAviso/primera/352009/20261218'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boletinoficial-gob-ar/get-notice", {
  "url": "https://www.boletinoficial.gob.ar/detalleAviso/primera/352009/20261218"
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
	result, err := c.Run(ctx, "boletinoficial-gob-ar/get-notice", sandbase.Params{
		"url": "https://www.boletinoficial.gob.ar/detalleAviso/primera/352009/20261218",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boletinoficial-gob-ar/get-notice` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full boletinoficial.gob.ar notice URL or /detalleAviso/{primera\|tercera}/{id}/{yyyymmdd} path.  |

## Details

This API retrieves the full text and metadata of a specific notice published on the Argentine Boletín Oficial. It requires either a complete notice URL or its relative path containing the section, notice ID, and publication date. The response includes the official document body, issuing entity, norm title, and regulatory codes.

### Use cases

- Archiving the complete text of government resolutions and administrative decrees.
- Extracting official norm codes and titles to update internal legal compliance databases.
- Monitoring regulatory decisions issued by specific public agencies or ministries.
- Retrieving the details of public procurement and hiring notices.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boletinoficial-gob-ar/get-notice" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.boletinoficial.gob.ar/detalleAviso/primera/352009/20261218"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full boletinoficial.gob.ar notice URL or /detalleAviso/{primera/tercera}/{id}/{yyyymmdd} path. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Ciudad de Buenos Aires, 15/12/2026 VISTO, EX-2024-03379306-APN-DGCA#BNMM, la Ley de Presupuesto General de la Administración Nacional N° 27.798 para el ejerc...",
  "id": "352009",
  "norm_code": "RESOL-2026-367-APN-BNMM#MCH",
  "norm_title": "Resolución 367/2026",
  "organism": "BIBLIOTECA NACIONAL DOCTOR MARIANO MORENO",
  "publication_date": "2026-12-18",
  "section": "primera",
  "url": "https://www.boletinoficial.gob.ar/detalleAviso/primera/352009/20261218"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body_text` | The full plain-text content of the published notice. |
| `id` | The unique numerical identifier assigned to the notice. |
| `norm_code` | The official administrative resolution or norm identifier code. |
| `norm_title` | The formal title or classification of the norm. |
| `organism` | The name of the government body, ministry, or entity that issued the notice. |
| `publication_date` | The date the notice was published, formatted as YYYY-MM-DD. |
| `section` | The gazette section where the notice appeared, such as primera or tercera. |
| `url` | The canonical web URL of the notice on boletinoficial.gob.ar. |

### Notes

- The input url parameter accepts either a full URL or a relative path formatted as /detalleAviso/{primera|tercera}/{id}/{yyyymmdd}.
- Supported sections in notice paths are limited to primera and tercera.
- To find notice IDs and paths for a specific date and section, query the [boletinoficial-gob-ar/list-section](list-section.md) endpoint.
- Data comes from Boletín Oficial de la and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boletinoficial-gob-ar/get-notice.json`](../../../catalog/models/boletinoficial-gob-ar/get-notice.json) · Store page: https://www.sandbase.ai/model/boletinoficial-gob-ar/get-notice
