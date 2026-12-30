# BOE (Boletín Oficial del Estado) Get Legislation API: pricing, parameters and code examples

`boe-es/get-legislation` · data API · BOE (Boletín Oficial del Estado) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/boe-bolet-n-oficial-del-estado.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=boe-es%2Fget-legislation#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up the title, rank, department, effective date, consolidation status, and ELI/HTML URLs of a specific Spanish law.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=boe-es%2Fget-legislation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=boe-es%2Fget-legislation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "boe-es/get-legislation", "id": "BOE-A-1978-31229"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('boe-es/get-legislation', {'id': 'BOE-A-1978-31229'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("boe-es/get-legislation", {
  "id": "BOE-A-1978-31229"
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
	result, err := c.Run(ctx, "boe-es/get-legislation", sandbase.Params{
		"id": "BOE-A-1978-31229",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/boe-es/get-legislation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | BOE consolidated legislation identifier (e.g. BOE-A-1978-31229). Pattern: ^[A-Za-z0-9-]+$.  |

## Details

This API retrieves metadata for consolidated Spanish legislation published in the Boletín Oficial del Estado (BOE). It accepts a unique BOE document identifier and returns attributes including legal rank, issuing department, effective dates, consolidation status, and official web links.

### Use cases

- Verifying the current consolidation status and validity dates of a Spanish law.
- Fetching the European Legislation Identifier (ELI) and official BOE portal link for legal document indexing.
- Looking up the issuing authority and legal rank for a specific disposition identifier.
- Checking the last update timestamp to detect revisions to consolidated legal texts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/boe-es/get-legislation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "BOE-A-1978-31229"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | Yes | BOE consolidated legislation identifier (e.g. BOE-A-1978-31229). Pattern: ^[A-Za-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "consolidation_status": "Finalizado",
  "department": "Cortes Generales",
  "disposition_date": "19781227",
  "effective_date": "19781229",
  "gazette": "Boletín Oficial del Estado",
  "id": "BOE-A-1978-31229",
  "official_number": null,
  "publication_date": "19781229",
  "rank": "Constitución",
  "scope": "Estatal",
  "source_url": "https://www.boe.es/datosabiertos/api/legislacion-consolidada/id/BOE-A-1978-31229/metadatos",
  "title": "Constitución Española.",
  "updated_at": "20261104T091715Z",
  "url_eli": "https://www.boe.es/eli/es/c/1978/12/27/(1)",
  "url_html": "https://www.boe.es/buscar/act.php?id=BOE-A-1978-31229"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The official BOE consolidated legislation identifier. |
| `title` | The formal title or denomination of the legal text. |
| `rank` | The legal category or hierarchy of the law, such as 'Constitución' or 'Ley'. |
| `department` | The government department, body, or institution that issued the law. |
| `effective_date` | The date the disposition took effect, formatted as YYYYMMDD. |
| `consolidation_status` | The processing status of the consolidated text, such as 'Finalizado'. |
| `url_eli` | The persistent European Legislation Identifier (ELI) URL for the act. |
| `url_html` | The direct URL to the consolidated legal text on the BOE website. |
| `updated_at` | The timestamp indicating when the metadata was last modified, formatted as YYYYMMDDThhmmssZ. |

### Notes

- The required `id` parameter must match the pattern `^[A-Za-z0-9-]+$` (for example, `BOE-A-1978-31229`).
- Dates including `disposition_date`, `effective_date`, and `publication_date` are returned as compact numeric strings in `YYYYMMDD` format.
- Identifiers for specific laws can be discovered using [boe-es/list-legislation](list-legislation.md).
- Data comes from BOE (Boletín Oficial del Estado) and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/boe-es/get-legislation.json`](../../../catalog/models/boe-es/get-legislation.json) · Store page: https://www.sandbase.ai/model/boe-es/get-legislation
