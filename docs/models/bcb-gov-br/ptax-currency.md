# Banco Central do Brasil open data Ptax Currency API: pricing, parameters and code examples

`bcb-gov-br/ptax-currency` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fptax-currency#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Rates for EUR, GBP, JPY, ...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fptax-currency#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fptax-currency#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/ptax-currency", "moeda": "EUR"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/ptax-currency', {'moeda': 'EUR'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/ptax-currency", {
  "moeda": "EUR"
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
	result, err := c.Run(ctx, "bcb-gov-br/ptax-currency", sandbase.Params{
		"moeda": "EUR",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/ptax-currency` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `top` | number |  | Top.  |
| `date` | string |  | One quotation date, YYYY-MM-DD. Mutually exclusive with the range. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `skip` | number |  | Skip.  |
| `moeda` | string | yes | Currency symbol from `ptax_currencies`, e.g. EUR. Pattern: ^[A-Za-z]{3}$.  |
| `end_date` | string |  | Range end (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | Range start (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API retrieves Banco Central do Brasil official PTAX exchange rate bulletins for non-BRL foreign currencies. It returns buy and sell rates against the Brazilian Real (BRL), along with US Dollar (USD) parities and bulletin classifications across intraday intervals. Requests require a valid three-letter currency code and either a specific date or an inclusive date range.

### Use cases

- Converting EUR, GBP, JPY, and other international currency balances into BRL for corporate financial reporting.
- Auditing intraday exchange rate movements across opening, intermediate, and closing PTAX bulletins.
- Tracking historical USD parity values for international foreign exchange operations.
- Reconciling customs and cross-border trade invoices against statutory central bank exchange benchmarks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/ptax-currency" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-09-18", "moeda": "EUR"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | One quotation date, YYYY-MM-DD. Mutually exclusive with the range. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `end_date` | string | No | Range end (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `moeda` | string | Yes | Currency symbol from `ptax_currencies`, e.g. EUR. Pattern: ^[A-Za-z]{3}$. |
| `skip` | number | No | Skip. |
| `start_date` | string | No | Range start (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `top` | number | No | Top. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "date": "2026-09-18",
  "end_date": null,
  "moeda": "EUR",
  "next_skip": null,
  "observed_at_ms": 1798477720333,
  "quotes": [
    {
      "cotacao_compra": 5.8993,
      "cotacao_venda": 5.9005,
      "data_hora_cotacao": "2026-09-18 10:02:17.05066",
      "paridade_compra": 1.1468,
      "paridade_venda": 1.1469,
      "tipo_boletim": "Abertura"
    }
  ],
  "start_date": null,
  "url": "https://olinda.bcb.gov.br/olinda/servico/PTAX/versao/v1/odata/CotacaoMoedaDia(moeda=@moeda,dataCotacao=@dataCotacao)?@moeda=%27EUR%27&@dataCotacao=%2709-18-2..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of quote records returned in the current response. |
| `moeda` | Three-letter ISO currency symbol evaluated in the query. |
| `quotes[].cotacao_compra` | Official central bank buying rate of the currency expressed in Brazilian Real (BRL). |
| `quotes[].cotacao_venda` | Official central bank selling rate of the currency expressed in Brazilian Real (BRL). |
| `quotes[].data_hora_cotacao` | Timestamp when the bulletin was recorded, in YYYY-MM-DD HH:MM:SS.ffffff format. |
| `quotes[].paridade_compra` | Buying parity rate of the foreign currency relative to the US Dollar (USD). |
| `quotes[].paridade_venda` | Selling parity rate of the foreign currency relative to the US Dollar (USD). |
| `quotes[].tipo_boletim` | Classification of the quotation bulletin, such as Abertura, Intermediário, or Fechamento PTAX. |
| `next_skip` | Offset value to pass into skip for the next page, or null if there are no more records. |

### Notes

- Supported currency codes for moeda must be retrieved from [bcb-gov-br/ptax-currencies](ptax-currencies.md); invalid codes return not_found.
- Supply either a single date or a start_date and end_date range in YYYY-MM-DD format; the single date and range parameters are mutually exclusive.
- Queries on weekends or exchange holidays legitimately return an empty quotes array.
- For direct USD to BRL exchange rate bulletins without parity calculations, use [bcb-gov-br/ptax-usd](ptax-usd.md).
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/ptax-currency.json`](../../../catalog/models/bcb-gov-br/ptax-currency.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/ptax-currency
