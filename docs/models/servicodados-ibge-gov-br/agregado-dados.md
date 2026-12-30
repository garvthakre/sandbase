# IBGE service data API Agregado Dados API: pricing, parameters and code examples

`servicodados-ibge-gov-br/agregado-dados` · data API · IBGE service data API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ibge-service-data-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=servicodados-ibge-gov-br%2Fagregado-dados#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Official population or household count of a Brazilian municipality, state or the country (Census 2022: 4709/93 population, 4712/381 occupied households, 4712/382 residents in households; estimates: 6579/9324), IPCA…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fagregado-dados#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=servicodados-ibge-gov-br%2Fagregado-dados#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "servicodados-ibge-gov-br/agregado-dados", "agregado": 1737}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('servicodados-ibge-gov-br/agregado-dados', {'agregado': 1737})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("servicodados-ibge-gov-br/agregado-dados", {
  "agregado": 1737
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
	result, err := c.Run(ctx, "servicodados-ibge-gov-br/agregado-dados", sandbase.Params{
		"agregado": 1737,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/servicodados-ibge-gov-br/agregado-dados` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `agregado` | number | yes | SIDRA table id, e.g. 4709 (Census 2022 population), 4712 (Census 2022 occupied households), 6579 (population estimates), 1737 (IPCA).  |
| `periodos` | string |  | `-N` (last N periods, default -6), `all`, one period (2024, 202408), a range (202401-202412) or a comma list (2020,2022). Pattern: ^(all\|-[0-9]{1,3}\|[0-9]{4,6}(-[0-9]{4,6})?(,[0-9]{4,6}(-[0-9]{4,6})?)*)$.  |
| `variaveis` | array |  | Variable ids from agregado_metadados; joined with `\|` upstream. Omit for `allxp` (every variable except percentages).  |
| `localidades` | array |  | Territorial selections; default N1 all (Brazil).  |
| `classificacao` | array |  | Classificacao.  |

## Details

Returns aggregated statistical series from IBGE's SIDRA database for specified variables, time periods, and geographic levels. Queries require a numeric table ID (`agregado`) and accept options for period ranges, specific variable IDs, territorial levels, and category classifications. It provides official Brazilian demographic, census, and macroeconomic data such as population counts, IPCA inflation, and unemployment.

### Use cases

- Retrieve the official 2022 Census resident population and occupied household counts for a specific municipality.
- Track recent monthly national IPCA inflation percentage changes over the last three to six months.
- Extract historical municipal GDP numbers across specific geographic regions for demographic and market analysis.
- Pull quarterly PNAD unemployment rates at the national or state level over a custom date range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/servicodados-ibge-gov-br/agregado-dados" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"agregado": 1737, "periodos": "-3", "variaveis": [63]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agregado` | number | Yes | SIDRA table id, e.g. 4709 (Census 2022 population), 4712 (Census 2022 occupied households), 6579 (population estimates), 1737 (IPCA). |
| `classificacao` | array<object> | No | Classificacao. |
| `localidades` | array<object> | No | Territorial selections; default N1 all (Brazil). |
| `periodos` | string | No | `-N` (last N periods, default -6), `all`, one period (2024, 202408), a range (202401-202412) or a comma list (2020,2022). Pattern: ^(all/-[0-9]{1,3}/[0-9]{4,6}(-[0-9]{4,6})?(,[0-9]{4,6}(-[0-9]{4,6})?)*)$. |
| `variaveis` | array<number> | No | Variable ids from agregado_metadados; joined with `/` upstream. Omit for `allxp` (every variable except percentages). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agregado": 1737,
  "observed_at_ms": 1798477809001,
  "source_url": "https://servicodados.ibge.gov.br/api/v3/agregados/1737/periodos/-3/variaveis/63?localidades=N1[all]",
  "value_count": 3,
  "variaveis": [
    {
      "id": "63",
      "resultados": [
        {
          "classificacoes": [],
          "series": [
            {
              "localidade": {
                "id": "1",
                "nivel": "...",
                "nome": "Brasil"
              },
              "serie": {
                "202609": "0.82",
                "202610": "0.14",
                "202611": "0.36"
              }
            }
          ]
        }
      ],
      "unidade": "%",
      "variavel": "IPCA - Variação mensal"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `agregado` | The numeric identifier of the SIDRA aggregate table being queried. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was retrieved. |
| `source_url` | The full upstream SIDRA API request URL used to generate the result. |
| `value_count` | The total number of individual observation values returned in the response. |
| `variaveis[].id` | The identifier of the returned statistical variable as a string. |
| `variaveis[].variavel` | The descriptive name of the statistical variable. |
| `variaveis[].unidade` | The unit of measurement for the variable's values, such as '%' or person count. |
| `variaveis[].resultados[].series[].localidade.id` | The identifier code for the geographic locality (e.g., '1' for Brazil, or a 7-digit IBGE municipality code). |
| `variaveis[].resultados[].series[].localidade.nivel.id` | The geographic level code of the locality, such as 'N1' for country, 'N3' for state, or 'N6' for municipality. |
| `variaveis[].resultados[].series[].serie` | Key-value map where keys are period codes (such as YYYYMM) and values are observation data strings or SIDRA status markers ('...', '-', 'X'). |

### Notes

- Observation values inside `serie` are returned as strings; special non-numeric strings like `...`, `-`, and `X` represent unavailable, zero, or confidential data in SIDRA.
- If geographic codes or variable IDs are unknown, lookup the relevant codes using [servicodados-ibge-gov-br/agregado-metadados](agregado-metadados.md) and [servicodados-ibge-gov-br/localidades](localidades.md).
- The `periodos` parameter accepts relative counts like `-3` (last 3 periods), single dates (`2024`), ranges (`202401-202412`), or comma-separated lists (`2020,2022`).
- Data comes from IBGE service data API and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/servicodados-ibge-gov-br/agregado-dados.json`](../../../catalog/models/servicodados-ibge-gov-br/agregado-dados.json) · Store page: https://www.sandbase.ai/model/servicodados-ibge-gov-br/agregado-dados
