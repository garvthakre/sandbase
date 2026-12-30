# Banco Central do Brasil open data Credit Rates Daily API: pricing, parameters and code examples

`bcb-gov-br/credit-rates-daily` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fcredit-rates-daily#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get institution-level daily credit interest rate rankings from Banco Central do Brasil by period start date, borrowing segment, and credit modality.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fcredit-rates-daily#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fcredit-rates-daily#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/credit-rates-daily"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/credit-rates-daily', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/credit-rates-daily", {});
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
	result, err := c.Run(ctx, "bcb-gov-br/credit-rates-daily", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/credit-rates-daily` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `top` | number |  | Rows per page; 1000 fetches a whole period (~800 rows).  |
| `skip` | number |  | Skip.  |
| `segmento` | string |  | PF: pessoa física (individuals); PJ: pessoa jurídica (companies). Omit for both.  |
| `modalidade` | string |  | Case- and accent-sensitive substring of the served modality label, e.g. 'veículos', 'Cartão de crédito', 'consignado', 'Capital de giro', 'Cheque especial'. credit_modalities lists the exact labels.  |
| `inicio_periodo` | string |  | Period start, YYYY-MM-DD, one of the `inicio_periodo` values of credit_periods (a business day). Omit for the newest published period. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

Returns institution-level daily credit interest rate rankings published by Banco Central do Brasil across borrowing segments and modalities for a five-business-day window. It accepts an optional period start date, segment filter, modality substring filter, and pagination parameters. If omitted, the endpoint defaults to the most recently published period.

### Use cases

- Compare vehicle loan interest rates across financial institutions for individual borrowers.
- Monitor working capital (capital de giro) financing costs across banks for legal entities.
- Benchmark revolving credit card (rotativo) and overdraft rates for competitive pricing analysis.
- Track historical institution rankings for specific payroll loan (consignado) modalities over past periods.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/credit-rates-daily" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `inicio_periodo` | string | No | Period start, YYYY-MM-DD, one of the `inicio_periodo` values of credit_periods (a business day). Omit for the newest published period. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `modalidade` | string | No | Case- and accent-sensitive substring of the served modality label, e.g. 'veículos', 'Cartão de crédito', 'consignado', 'Capital de giro', 'Cheque especial'. credit_modalities lists the exact labels. |
| `segmento` | string | No | PF: pessoa física (individuals); PJ: pessoa jurídica (companies). Omit for both. |
| `skip` | number | No | Skip. |
| `top` | number | No | Rows per page; 1000 fetches a whole period (~800 rows). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "default_period": true,
  "fim_periodo": "2026-12-11",
  "inicio_periodo": "2026-12-07",
  "modalidade": null,
  "next_skip": 100,
  "observed_at_ms": 1798474791663,
  "rows": [
    {
      "fim_periodo": "2026-12-11",
      "inicio_periodo": "2026-12-07",
      "instituicao_financeira": "SINOSSERRA S/A - SCFI",
      "modalidade": "Aquisição de outros bens - Prefixado",
      "posicao": 1,
      "segmento": "PESSOA FÍSICA",
      "segmento_sigla": "PF",
      "taxa_juros_ao_ano": 2.55,
      "taxa_juros_ao_mes": 0.21
    }
  ],
  "segmento": null,
  "skip": 0,
  "top": 100,
  "url": "https://olinda.bcb.gov.br/olinda/servico/taxaJuros/versao/v1/odata/TaxasJurosDiariaPorInicioPeriodo(InicioPeriodo=@InicioPeriodo)?@InicioPeriodo=%2712-07-202..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `inicio_periodo` | Start date of the observation period in YYYY-MM-DD format. |
| `fim_periodo` | End date of the observation period in YYYY-MM-DD format. |
| `count` | Number of rate records returned in the current response page. |
| `next_skip` | Offset value to supply in `skip` to retrieve the next page of results. |
| `rows[].instituicao_financeira` | Official name of the financial institution offering the loan. |
| `rows[].modalidade` | Specific credit modality label, such as vehicle acquisition or working capital. |
| `rows[].posicao` | Rank of the financial institution within the modality, ordered from lowest to highest interest rate. |
| `rows[].segmento_sigla` | Borrower classification code: PF for natural persons (pessoa física) or PJ for legal entities (pessoa jurídica). |
| `rows[].taxa_juros_ao_mes` | Average monthly interest rate expressed as a percentage. |
| `rows[].taxa_juros_ao_ano` | Average annualized interest rate expressed as a percentage. |

### Notes

- The `inicio_periodo` parameter requires a valid business day start matching values from [credit-periods](credit-periods.md); passing an invalid period returns a not found status.
- Filtering by `modalidade` uses a case-sensitive and accent-sensitive substring match; available modality names can be checked via [credit-modalities](credit-modalities.md).
- Pagination is controlled using `top` and `skip`, where `top=1000` fetches all records for a full period (typically around 800 rows).
- If a selected period contains no matching rows for the given filters, the response returns `count: 0` alongside a warning flag.
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/credit-rates-daily.json`](../../../catalog/models/bcb-gov-br/credit-rates-daily.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/credit-rates-daily
