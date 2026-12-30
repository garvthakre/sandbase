# Banco Central do Brasil open data Credit Modalities API: pricing, parameters and code examples

`bcb-gov-br/credit-modalities` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fcredit-modalities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover which credit modalities exist for individuals or companies and which function (daily or monthly) serves them, before querying rankings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fcredit-modalities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fcredit-modalities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/credit-modalities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/credit-modalities', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/credit-modalities", {});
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
	result, err := c.Run(ctx, "bcb-gov-br/credit-modalities", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/credit-modalities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tipo` | string |  | D: daily (per period) modalities; M: monthly modalities.  |
| `segmento` | string |  | Keep one segment only.  |

## Details

This API returns the reference catalog of credit modalities and borrower segments monitored by the Central Bank of Brazil. It indicates the exact modality names, internal codes, and whether each modality publishes daily or monthly interest rate rankings. Requests accept optional filter parameters for borrower segment and reporting frequency.

### Use cases

- Look up the exact string required for modality filters in credit rate ranking queries.
- Determine whether a given credit product publishes daily or monthly interest rate data.
- Map credit modality names to their official numeric identifiers and segment codes.
- Filter available credit modalities by individual (PF) or corporate (PJ) borrower types.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/credit-modalities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `segmento` | string | No | Keep one segment only. |
| `tipo` | string | No | D: daily (per period) modalities; M: monthly modalities. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 29,
  "modalities": [
    {
      "codigo_modalidade": "402101",
      "codigo_segmento": "1",
      "funcao": "credit_rates_daily",
      "modalidade": "Aquisição de outros bens - Prefixado",
      "segmento": "Pessoa Física",
      "segmento_sigla": "PF",
      "tipo_modalidade": "D"
    }
  ],
  "observed_at_ms": 1798474790758,
  "segmento": null,
  "tipo": null,
  "total": 29,
  "url": "https://www.bcb.gov.br/api/servico/sitebcb/HistoricoTaxaJurosDiario/ParametrosConsulta"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of credit modalities returned in the current response. |
| `total` | Total number of available credit modalities across all segments. |
| `modalities[].codigo_modalidade` | Numeric code identifying the specific credit modality. |
| `modalities[].codigo_segmento` | Numeric code for the borrower segment, where '1' represents individuals (PF) and '2' represents legal entities (PJ). |
| `modalities[].funcao` | Target API function name used to retrieve rate rankings for this modality. |
| `modalities[].modalidade` | Exact text label of the credit modality, used as the query string in rate endpoints. |
| `modalities[].segmento` | Full name of the borrower segment (e.g., 'Pessoa Física'). |
| `modalities[].segmento_sigla` | Two-letter abbreviation of the borrower segment ('PF' or 'PJ'). |
| `modalities[].tipo_modalidade` | Reporting frequency flag: 'D' for daily (per period) or 'M' for monthly. |
| `observed_at_ms` | Unix timestamp in milliseconds when the parameter table was recorded. |

### Notes

- Filter by borrower category using `segmento` set to 'PF' (individuals) or 'PJ' (corporations).
- Filter by publication cycle using `tipo` set to 'D' for daily-period data or 'M' for monthly data.
- Use the value from `modalidade` as the input parameter when querying [bcb-gov-br/credit-rates-daily](credit-rates-daily.md) or [bcb-gov-br/credit-rates](credit-rates.md).
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/credit-modalities.json`](../../../catalog/models/bcb-gov-br/credit-modalities.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/credit-modalities
