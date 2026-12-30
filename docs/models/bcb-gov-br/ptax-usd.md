# Banco Central do Brasil open data Ptax Usd API: pricing, parameters and code examples

`bcb-gov-br/ptax-usd` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fptax-usd#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

USD/BRL PTAX for a day or a range.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fptax-usd#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fptax-usd#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/ptax-usd", "date": "2026-09-18"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/ptax-usd', {'date': '2026-09-18'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/ptax-usd", {
  "date": "2026-09-18"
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
	result, err := c.Run(ctx, "bcb-gov-br/ptax-usd", sandbase.Params{
		"date": "2026-09-18",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/ptax-usd` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `top` | number |  | Rows per page (OData $top).  |
| `date` | string |  | One quotation date, YYYY-MM-DD. Mutually exclusive with the range. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `skip` | number |  | Rows to skip (OData $skip); pass `next_skip` from the previous page.  |
| `end_date` | string |  | Range end (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | Range start (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API retrieves official Banco Central do Brasil PTAX foreign exchange closing rates for USD/BRL. It accepts either a single date or a date range with optional pagination parameters. The output includes official buy and sell quotes expressed in Brazilian Reais per US Dollar.

### Use cases

- Auditing daily financial contract settlements that reference the official USD/BRL closing PTAX rate.
- Constructing historical foreign exchange rate time series for US Dollar to Brazilian Real valuations.
- Converting corporate balance sheet line items from USD to BRL using official end-of-day central bank quotes.
- Retrieving the latest daily buy and sell foreign exchange benchmarks for import and export invoicing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/ptax-usd" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-09-18"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | One quotation date, YYYY-MM-DD. Mutually exclusive with the range. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `end_date` | string | No | Range end (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `skip` | number | No | Rows to skip (OData $skip); pass `next_skip` from the previous page. |
| `start_date` | string | No | Range start (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `top` | number | No | Rows per page (OData $top). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "date": "2026-09-18",
  "end_date": null,
  "moeda": "USD",
  "next_skip": null,
  "observed_at_ms": 1798477726677,
  "quotes": [
    {
      "cotacao_compra": 5.1569,
      "cotacao_venda": 5.1575,
      "data_hora_cotacao": "2026-09-18 13:03:34.742036"
    }
  ],
  "start_date": null,
  "url": "https://olinda.bcb.gov.br/olinda/servico/PTAX/versao/v1/odata/CotacaoDolarDia(dataCotacao=@dataCotacao)?@dataCotacao=%2709-18-2026%27&$top=100&$skip=0&$forma..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of quote records returned in the current response. |
| `date` | The specific query date for the quotation in YYYY-MM-DD format, or null if querying a date range. |
| `moeda` | The standard currency code for the foreign currency being quoted, which is USD. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the quotation data was captured. |
| `quotes[].cotacao_compra` | The official buying exchange rate expressed in Brazilian Reais (BRL) per one US Dollar (USD). |
| `quotes[].cotacao_venda` | The official selling exchange rate expressed in Brazilian Reais (BRL) per one US Dollar (USD). |
| `quotes[].data_hora_cotacao` | The precise timestamp of the quotation bulletin in YYYY-MM-DD HH:MM:SS.SSSSSS format. |
| `next_skip` | The offset value to supply to the skip parameter to fetch the subsequent page of results, or null if no further pages exist. |
| `url` | The underlying source query URL used to retrieve the quotation dataset. |

### Notes

- Supply either date for a single day or start_date and end_date for a range; these query modes are mutually exclusive.
- Dates must strictly follow the YYYY-MM-DD format.
- Weekends and Brazilian federal holidays have no issued bulletins, resulting in an empty quotes array and a count of 0.
- To retrieve PTAX rates for foreign currencies other than the US Dollar, use the [bcb-gov-br/ptax-currency](ptax-currency.md) API.
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/ptax-usd.json`](../../../catalog/models/bcb-gov-br/ptax-usd.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/ptax-usd
