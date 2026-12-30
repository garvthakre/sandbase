# Banco Central do Brasil open data Pix Statistics API: pricing, parameters and code examples

`bcb-gov-br/pix-statistics` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fpix-statistics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

PIX volumes by municipality or segment, registered keys, DICT users.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fpix-statistics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fpix-statistics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/pix-statistics", "dataset": "transacoes_por_municipio"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/pix-statistics', {'dataset': 'transacoes_por_municipio'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/pix-statistics", {
  "dataset": "transacoes_por_municipio"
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
	result, err := c.Run(ctx, "bcb-gov-br/pix-statistics", sandbase.Params{
		"dataset": "transacoes_por_municipio",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/pix-statistics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `top` | number |  | Page size.  |
| `data` | string |  | Month-end date YYYY-MM-DD for `chaves` (e.g. 2026-08-31). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `skip` | number |  | Must be 0: Pix_DadosAbertos rejects $skip on the server. Kept for symmetry with the other Olinda functions.  |
| `estado` | string |  | `transacoes_por_municipio`: exact state name as served, upper case, e.g. SÃO PAULO.  |
| `ano_mes` | string |  | Month yyyyMM, e.g. 202507. Required by `transacoes_por_municipio` and `estatisticas_transacoes`. Pattern: ^[0-9]{6}$.  |
| `dataset` | string | yes | Dataset.  |
| `municipio_ibge` | number |  | `transacoes_por_municipio`: IBGE municipality code, e.g. 3550308.  |

## Details

This API provides open data statistics on Brazil's Pix payment network, covering transaction volumes, participant counts, registered key metrics, and directory user counts. Depending on the chosen dataset, requests require either an 'ano_mes' parameter in YYYYMM format for monthly transaction statistics or a 'data' parameter in YYYY-MM-DD format for month-end key statistics. Queries can optionally be filtered by Brazilian state name or IBGE municipality code.

### Use cases

- Compare Pix transaction counts and monetary values between individuals and businesses across municipalities.
- Evaluate regional Pix payment adoption by aggregating transaction volume across Brazilian states.
- Monitor registered Pix key counts across financial institutions and key types.
- Track monthly net growth of registered users in the DICT database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/pix-statistics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ano_mes": "202507", "dataset": "transacoes_por_municipio"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ano_mes` | string | No | Month yyyyMM, e.g. 202507. Required by `transacoes_por_municipio` and `estatisticas_transacoes`. Pattern: ^[0-9]{6}$. |
| `data` | string | No | Month-end date YYYY-MM-DD for `chaves` (e.g. 2026-08-31). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `dataset` | string | Yes | Dataset. |
| `estado` | string | No | `transacoes_por_municipio`: exact state name as served, upper case, e.g. SÃO PAULO. |
| `municipio_ibge` | number | No | `transacoes_por_municipio`: IBGE municipality code, e.g. 3550308. |
| `skip` | number | No | Must be 0: Pix_DadosAbertos rejects $skip on the server. Kept for symmetry with the other Olinda functions. |
| `top` | number | No | Page size. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "entity": "TransacoesPixPorMunicipio",
  "next_skip": null,
  "observed_at_ms": 1798477731132,
  "rows": [
    {
      "AnoMes": 202507,
      "Estado": "PARANÁ",
      "Estado_Ibge": 41,
      "Municipio": "BOCAIÚVA DO SUL",
      "Municipio_Ibge": 4103107,
      "QT_PES_PagadorPF": 7952,
      "QT_PES_PagadorPJ": 545,
      "QT_PES_RecebedorPF": 7839,
      "QT_PES_RecebedorPJ": 529,
      "QT_PagadorPF": 276227,
      "QT_PagadorPJ": 21417,
      "QT_RecebedorPF": 150090,
      "QT_RecebedorPJ": 44417,
      "Regiao": "SUL",
      "Sigla_Regiao": "SU",
      "VL_PagadorPF": 42653957.98,
      "VL_PagadorPJ": 38385856.9,
      "VL_RecebedorPF": 46041852.14,
      "VL_RecebedorPJ": 33169659.66
    }
  ],
  "servico": "Pix_DadosAbertos",
  "skip": 0,
  "top": 100,
  "url": "https://olinda.bcb.gov.br/olinda/servico/Pix_DadosAbertos/versao/v1/odata/TransacoesPixPorMunicipio(DataBase=@DataBase)?@DataBase=%27202507%27&$filter=AnoMes..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of rows returned in the current response. |
| `rows[].AnoMes` | Reference month for the statistics, formatted as an integer YYYYMM. |
| `rows[].Municipio` | Name of the municipality where the transactions occurred. |
| `rows[].Municipio_Ibge` | Seven-digit IBGE geographic code identifying the municipality. |
| `rows[].QT_PES_PagadorPF` | Number of distinct individual payers (Pessoa Física) who sent Pix transactions during the month. |
| `rows[].QT_PagadorPF` | Total count of Pix transactions sent by individual payers (Pessoa Física). |
| `rows[].VL_PagadorPF` | Total monetary value in Brazilian Real (BRL) sent by individual payers. |
| `rows[].VL_RecebedorPJ` | Total monetary value in Brazilian Real (BRL) received by corporate entities (Pessoa Jurídica). |

### Notes

- Server-side offset pagination is not supported; 'skip' must always be set to 0, and retrieving more data requires raising 'top' (up to 1000) or filtering by 'estado' or 'municipio_ibge'.
- A 'count' of 0 means the requested date or month has not been published yet due to monthly reporting lag.
- The 'ano_mes' parameter requires a 6-digit 'YYYYMM' string, while 'data' requires a month-end 'YYYY-MM-DD' string.
- For broader non-Pix payment volume metrics in Brazil, refer to [Payment Statistics](payment-statistics.md).
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/pix-statistics.json`](../../../catalog/models/bcb-gov-br/pix-statistics.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/pix-statistics
