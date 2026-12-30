# Banco Central do Brasil open data Credit Rates API: pricing, parameters and code examples

`bcb-gov-br/credit-rates` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fcredit-rates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Compare mortgage (financiamento imobiliário) lending rates by bank for a month.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fcredit-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fcredit-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/credit-rates", "mes": "Ago-2026"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/credit-rates', {'mes': 'Ago-2026'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/credit-rates", {
  "mes": "Ago-2026"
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
	result, err := c.Run(ctx, "bcb-gov-br/credit-rates", sandbase.Params{
		"mes": "Ago-2026",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/credit-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `mes` | string | yes | Month: YYYY-MM (e.g. 2026-08) or the server's Mmm-yyyy Portuguese abbreviation (Jan, Fev, Mar, Abr, Mai, Jun, Jul, Ago, Set, Out, Nov, Dez). Pattern: ^([0-9]{4}-[0-9]{2}\|[A-Za-z]{3}-[0-9]{4})$.  |
| `top` | number |  | Top.  |
| `skip` | number |  | Skip.  |
| `modalidade` | string |  | Case-sensitive substring of the modality name, e.g. 'imobiliário' or 'Cartão de crédito'.  |

## Details

This API returns monthly average credit interest rates and institutional rankings for individual real estate financing (financiamento imobiliário) from Banco Central do Brasil. It requires a target month and returns monthly and annual percentage rates across lending institutions. It covers only the six residential mortgage modalities; all other credit types are published in daily cycles.

### Use cases

- Compare monthly and annual mortgage lending rates across commercial banks for a specific month.
- Benchmark an institution's real estate financing position against the lowest market rates.
- Track historical monthly shifts in Brazilian home financing interest rates.
- Filter mortgage offerings by contract type, such as fixed-rate or market-indexed credit lines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/credit-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"mes": "Ago-2026"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `mes` | string | Yes | Month: YYYY-MM (e.g. 2026-08) or the server's Mmm-yyyy Portuguese abbreviation (Jan, Fev, Mar, Abr, Mai, Jun, Jul, Ago, Set, Out, Nov, Dez). Pattern: ^([0-9]{4}-[0-9]{2}/[A-Za-z]{3}-[0-9]{4})$. |
| `modalidade` | string | No | Case-sensitive substring of the modality name, e.g. 'imobiliário' or 'Cartão de crédito'. |
| `skip` | number | No | Skip. |
| `top` | number | No | Top. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 38,
  "entity": "TaxasJurosMensalPorMes",
  "next_skip": null,
  "observed_at_ms": 1798474791999,
  "rows": [
    {
      "InstituicaoFinanceira": "CAIXA ECONOMICA FEDERAL",
      "Mes": "Ago-2026",
      "Modalidade": "Financiamento imobiliário com taxas de mercado - Prefixado",
      "Posicao": 1,
      "TaxaJurosAoAno": 10.76,
      "TaxaJurosAoMes": 0.86
    }
  ],
  "servico": "taxaJuros",
  "skip": 0,
  "top": 100,
  "url": "https://olinda.bcb.gov.br/olinda/servico/taxaJuros/versao/v1/odata/TaxasJurosMensalPorMes(Mes=@Mes)?@Mes=%27Ago-2026%27&$top=100&$skip=0&$format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of institution-rate records returned for the query. |
| `next_skip` | Offset value to supply in the `skip` parameter for the next page, or null if no further records remain. |
| `rows[].InstituicaoFinanceira` | Official trade name of the financial institution. |
| `rows[].Mes` | Reporting month formatted as a Portuguese month abbreviation and year, such as 'Ago-2026'. |
| `rows[].Modalidade` | Name of the credit modality, specifying the mortgage rate structure and indexation. |
| `rows[].Posicao` | Ascending rank of the institution within the modality based on interest rate. |
| `rows[].TaxaJurosAoMes` | Average monthly interest rate expressed as a percentage. |
| `rows[].TaxaJurosAoAno` | Average annualized interest rate expressed as a percentage. |

### Notes

- The `mes` parameter accepts standard ISO format `YYYY-MM` (e.g., '2026-08') or the server's three-letter Portuguese abbreviation (e.g., 'Ago-2026').
- A `count` of 0 indicates that data for the requested month has not yet been published.
- The optional `modalidade` parameter performs a case- and accent-sensitive substring search against mortgage modality names.
- This endpoint only lists mortgage modalities; for payroll loans, credit cards, overdrafts, and corporate lending, use [credit_rates_daily](credit-rates-daily.md), or inspect [credit_modalities](credit-modalities.md) for standard modality names.
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/credit-rates.json`](../../../catalog/models/bcb-gov-br/credit-rates.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/credit-rates
