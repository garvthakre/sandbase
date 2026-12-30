# IBGE service data API Calendario API: pricing, parameters and code examples

`servicodados-ibge-gov-br/calendario` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Fcalendario#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When the next IPCA / PNAD / PIB release is scheduled, or the release history of a product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fcalendario#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fcalendario#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/calendario"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/calendario', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/calendario", {});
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/calendario", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/calendario` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `de` | string |  | Release date on or after, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `ate` | string |  | Release date on or before, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `qtd` | number |  | Items per page (default 10).  |
| `page` | number |  | Page.  |
| `produto` | string |  | Product id or alias; omit for every product. Pattern: ^[a-z0-9-]{1,120}$.  |

## Details

This API returns scheduled and historical publication dates for official IBGE surveys, reports, and economic indicators. It accepts optional filters for a specific product ID or alias, as well as date bounds defining the release window. All results are paginated.

### Use cases

- Tracking upcoming release dates for major economic indicators such as IPCA, PNAD, and GDP.
- Scheduling automated data ingestion jobs to run immediately after a survey publication.
- Auditing the historical publication schedule and release cadences for a specific statistical series.
- Displaying a calendar of upcoming official government data releases on a financial dashboard.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/calendario" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ate` | string | No | Release date on or before, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `de` | string | No | Release date on or after, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `page` | number | No | Page. |
| `produto` | string | No | Product id or alias; omit for every product. Pattern: ^[a-z0-9-]{1,120}$. |
| `qtd` | number | No | Items per page (default 10). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2454,
  "items": [
    {
      "alias_produto": "pesquisas-trimestrais-do-abate-de-animais-do-leite-do-couro-e-da-producao-de-ovos-de-galinha",
      "ano_referencia_fim": 2026,
      "ano_referencia_inicio": 2026,
      "data_divulgacao": "23/03/2027 12:00:00",
      "descricao": "",
      "descricao_produto": "",
      "id": 4365,
      "link": "",
      "mes_referencia_fim": 12,
      "mes_referencia_inicio": 10,
      "nome_produto": "Pesquisas Trimestrais do Abate de Animais, do Leite, do Couro e da Produção de Ovos de Galinha",
      "produto_id": 19111,
      "tipo": "Divulgação de Indicadores",
      "tipo_id": 1,
      "titulo": "Pesquisas Trimestrais do Abate de Animais, do Leite, do Couro e da Produção de Ovos de Galinha"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474953420,
  "page": 1,
  "source_url": "https://servicodados.ibge.gov.br/api/v3/calendario/?qtd=10&page=1",
  "total_pages": 246
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of calendar release events matching the request parameters. |
| `total_pages` | Total number of available pages based on the selected items-per-page limit. |
| `items[].produto_id` | Numeric identifier of the statistical product or survey. |
| `items[].alias_produto` | URL-friendly text slug identifying the product. |
| `items[].titulo` | Title or headline of the scheduled release. |
| `items[].data_divulgacao` | Scheduled date and time of the release formatted as DD/MM/YYYY HH:MM:SS. |
| `items[].mes_referencia_inicio` | Starting calendar month (1 to 12) of the survey reference period. |
| `items[].ano_referencia_inicio` | Starting four-digit calendar year of the survey reference period. |
| `items[].tipo` | Classification of the release event, such as indicator dissemination. |

### Notes

- Date filters 'de' (start) and 'ate' (end) must follow the YYYY-MM-DD format.
- Filter releases for a specific report using either its numeric ID or string slug in the 'produto' query parameter.
- Pagination is controlled using 'page' and 'qtd' (number of records per page, which defaults to 10).
- To fetch the statistical datasets released on these dates, refer to [servicodados-ibge-gov-br/agregados](agregados.md).
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/calendario.json`](../../../catalog/models/servicodados-ibge-gov-br/calendario.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/calendario
