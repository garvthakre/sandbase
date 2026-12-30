# IBGE service data API Agregado Metadados API: pricing, parameters and code examples

`servicodados-ibge-gov-br/agregado-metadados` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Fagregado-metadados#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pick the variavel ids, classificacao/categoria ids, nivel and periods to pass to agregado_dados.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fagregado-metadados#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fagregado-metadados#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/agregado-metadados", "agregado": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/agregado-metadados', {'agregado': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/agregado-metadados", {
  "agregado": 10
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/agregado-metadados", sandbase.Params{
		"agregado": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/agregado-metadados` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `agregado` | number | yes | SIDRA table id, e.g. 1737 (IPCA), 4709 (Census 2022 population), 4712 (Census 2022 occupied households), 6579 (population estimates), 4099 (PNAD unemployment), 5938 (municipal GDP).  |
| `include_periodos` | boolean |  | Also fetch /periodos and return every period id (monthly tables have hundreds).  |
| `localidades_nivel` | string |  | Also fetch /localidades/{nivel} and return the localities the table offers at that level (N3 = 27 states; N6 = up to 5,570 municipalities). Pattern: ^N[0-9]{1,3}$.  |

## Details

This API retrieves metadata for a specified IBGE SIDRA aggregate table, including its survey name, subject, date ranges, available geographic levels, variables, and classification categories. It requires the numeric SIDRA table identifier as an input parameter, with optional flags to include the full list of periods and supported localities.

### Use cases

- Look up valid variable IDs and measurement units before querying data from a specific SIDRA aggregate.
- Check the start and end dates of a survey table to determine the available historical time range.
- Identify supported geographic aggregation levels such as municipalities (N6) or states (N3) for a given survey.
- Retrieve classification category IDs needed to construct targeted data queries in the aggregate data API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/agregado-metadados" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agregado": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agregado` | number | Yes | SIDRA table id, e.g. 1737 (IPCA), 4709 (Census 2022 population), 4712 (Census 2022 occupied households), 6579 (population estimates), 4099 (PNAD unemployment), 5938 (municipal GDP). |
| `include_periodos` | boolean | No | Also fetch /periodos and return every period id (monthly tables have hundreds). |
| `localidades_nivel` | string | No | Also fetch /localidades/{nivel} and return the localities the table offers at that level (N3 = 27 states; N6 = up to 5,570 municipalities). Pattern: ^N[0-9]{1,3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "assunto": "Emprego",
  "classificacoes": [],
  "id": 10,
  "localidades": null,
  "nivel_territorial": {
    "administrativo": [
      "N7"
    ],
    "especial": [],
    "ibge": [
      "N110"
    ]
  },
  "nome": "População ocupada de 15 anos e mais (série encerrada)",
  "observed_at_ms": 1798474961311,
  "periodicidade": {
    "fim": 200212,
    "frequencia": "mensal",
    "inicio": 199101
  },
  "periodos": null,
  "pesquisa": "Pesquisa Mensal de Emprego",
  "source_url": "https://servicodados.ibge.gov.br/api/v3/agregados/10/metadados",
  "url": "https://sidra.ibge.gov.br/tabela/10",
  "variaveis": [
    {
      "id": 5,
      "nome": "População ocupada de 15 anos e mais de idade",
      "sumarizacao": [],
      "unidade": "Habitantes"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The numeric identifier of the SIDRA aggregate table. |
| `nome` | The descriptive title of the aggregate table. |
| `pesquisa` | The name of the underlying IBGE survey responsible for the data. |
| `assunto` | The primary subject or topic classification of the dataset. |
| `periodicidade.frequencia` | The publication frequency of the survey, such as 'mensal' or 'anual'. |
| `periodicidade.inicio` | The earliest available period in the dataset formatted as an integer (e.g., YYYYMM for monthly tables). |
| `periodicidade.fim` | The latest available period in the dataset formatted as an integer. |
| `nivel_territorial.administrativo[]` | List of administrative territorial level codes supported by the table, such as 'N7'. |
| `variaveis[].id` | The unique numeric identifier for a variable within this table. |
| `variaveis[].unidade` | The unit of measurement used for the variable values, such as 'Habitantes'. |

### Notes

- Construct query parameters from the returned `variaveis`, `classificacoes`, and `nivel_territorial` to query values using [servicodados-ibge-gov-br/agregado-dados](agregado-dados.md).
- The `localidades_nivel` parameter requires a level string matching the pattern `^N[0-9]{1,3}$` (for example, `N3` for states or `N6` for municipalities).
- The `periodos` and `localidades` keys return `null` unless explicitly requested via `include_periodos` and `localidades_nivel` respectively.
- If an invalid or non-existent table ID is supplied in `agregado`, the endpoint returns a not found response.
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/agregado-metadados.json`](../../../catalog/models/servicodados-ibge-gov-br/agregado-metadados.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/agregado-metadados
