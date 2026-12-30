# IBGE service data API Agregados API: pricing, parameters and code examples

`servicodados-ibge-gov-br/agregados` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Fagregados#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the agregado id (and then, with agregado_metadados, the variable and classification ids) before calling agregado_dados.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fagregados#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fagregados#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/agregados", "assunto": 148}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/agregados', {'assunto': 148})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/agregados", {
  "assunto": 148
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/agregados", sandbase.Params{
		"assunto": 148,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/agregados` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page (default 50).  |
| `nivel` | string |  | Territorial level the table must offer: N1 Brazil, N2 macro-region, N3 UF, N6 municipality... Pattern: ^N[0-9]{1,3}$.  |
| `query` | string |  | Substring matched (case- and accent-insensitive) against the table name or the survey name, e.g. `ipca`, `populacao residente estimada`.  |
| `offset` | number |  | next_offset from the previous page.  |
| `assunto` | number |  | Subject id (e.g. 148). See the agregados docs for the list.  |
| `periodo` | string |  | Period the table must cover (e.g. 2024 or 202401). Pattern: ^[0-9]{4,6}$.  |
| `classificacao` | number |  | Classification id the table must carry.  |
| `periodicidade` | string |  | Periodicity code: P1 annual, P5 monthly, P8 quarterly, P13 census... Pattern: ^P[0-9]{1,2}$.  |

## Details

This endpoint searches and filters the IBGE SIDRA catalog of statistical aggregate tables (agregados). It returns a paginated list of tables matching server-side criteria such as subject, geographic level, and periodicity, or a client-side text query. You must provide at least one filter parameter or text query to narrow down the ~8,000 available tables.

### Use cases

- Locate the table ID for a specific survey topic like water treatment or basic sanitation.
- Filter available tables that provide municipal-level (N6) statistics for a specific subject.
- Find tables covering quarterly or monthly indicators using periodicity codes like P5 or P8.
- Retrieve the table identifier needed to query metadata and data in downstream SIDRA endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/agregados" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"assunto": 148}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `assunto` | number | No | Subject id (e.g. 148). See the agregados docs for the list. |
| `classificacao` | number | No | Classification id the table must carry. |
| `limit` | number | No | Rows per page (default 50). |
| `nivel` | string | No | Territorial level the table must offer: N1 Brazil, N2 macro-region, N3 UF, N6 municipality... Pattern: ^N[0-9]{1,3}$. |
| `offset` | number | No | next_offset from the previous page. |
| `periodicidade` | string | No | Periodicity code: P1 annual, P5 monthly, P8 quarterly, P13 census... Pattern: ^P[0-9]{1,2}$. |
| `periodo` | string | No | Period the table must cover (e.g. 2024 or 202401). Pattern: ^[0-9]{4,6}$. |
| `query` | string | No | Substring matched (case- and accent-insensitive) against the table name or the survey name, e.g. `ipca`, `populacao residente estimada`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "items": [
    {
      "id": "1364",
      "nome": "Número de municípios, total e os com serviço de abastecimento de água, por tipo de tratamento da água",
      "pesquisa_id": "SB",
      "pesquisa_nome": "Pesquisa Nacional de Saneamento Básico",
      "url": "https://sidra.ibge.gov.br/tabela/1364"
    }
  ],
  "next_offset": 50,
  "observed_at_ms": 1798477805776,
  "source_url": "https://servicodados.ibge.gov.br/api/v3/agregados?assunto=148",
  "total": 83
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of table records returned in the current response page. |
| `items[]` | List of aggregate table definitions matching the search criteria. |
| `items[].id` | The unique numeric identifier of the SIDRA aggregate table, represented as a string. |
| `items[].nome` | The descriptive title of the aggregate table. |
| `items[].pesquisa_id` | The short code identifying the survey source, such as 'SB' for basic sanitation. |
| `items[].pesquisa_nome` | The full name of the survey that generated the table. |
| `items[].url` | Direct URL to view the table on the public IBGE SIDRA web portal. |
| `next_offset` | The offset value to pass into the next request to fetch the subsequent page of results. |
| `total` | The total number of tables matching the query across all pages. |

### Notes

- Results do not include variable or period details; use [servicodados-ibge-gov-br/agregado-metadados](agregado-metadados.md) with the returned `id` to discover available variables and classifications.
- Filter by territorial level using strings formatted as `N` followed by digits (e.g., `N1` for Brazil, `N6` for municipalities), and periodicity with `P` followed by digits (e.g., `P1` for annual, `P5` for monthly).
- Pagination is controlled via `limit` (default 50) and `offset`, where the next page index is provided by `next_offset`.
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/agregados.json`](../../../catalog/models/servicodados-ibge-gov-br/agregados.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/agregados
