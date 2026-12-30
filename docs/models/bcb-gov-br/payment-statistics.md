# Banco Central do Brasil open data Payment Statistics API: pricing, parameters and code examples

`bcb-gov-br/payment-statistics` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fpayment-statistics#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

SPI settlement volumes, payment-instrument mix, cash in circulation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fpayment-statistics#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fpayment-statistics#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/payment-statistics", "dataset": "spi_pix_liquidados"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/payment-statistics', {'dataset': 'spi_pix_liquidados'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/payment-statistics", {
  "dataset": "spi_pix_liquidados"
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
	result, err := c.Run(ctx, "bcb-gov-br/payment-statistics", sandbase.Params{
		"dataset": "spi_pix_liquidados",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/payment-statistics` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `top` | number |  | Top.  |
| `skip` | number |  | Rows to skip; only `dinheiro_em_circulacao` accepts a non-zero value (SPI and MPV answer 500 to $skip).  |
| `ano_mes` | string |  | First month yyyyMM (inclusive); required by `meios_pagamento_mensal`, which returns that month and the later ones newest first. Pattern: ^[0-9]{6}$.  |
| `dataset` | string | yes | Dataset.  |

## Details

This API provides payment system and cash circulation statistics from the Central Bank of Brazil, covering daily Pix settlements, intraday volumes, SPI network availability, monthly payment instrument totals, and physical currency. Requests require specifying a target dataset, along with an optional row limit and a required starting month parameter for monthly payment instrument queries.

### Use cases

- Tracking daily settled transaction counts, values, and average ticket sizes processed through the Pix SPI network.
- Analyzing the historical volume shift among payment instruments such as Pix, TED, boleto, and cheques over monthly intervals.
- Monitoring the operational availability index of the SPI settlement system against minimum regulatory targets.
- Measuring the quantity and value of physical banknotes and coins in circulation categorized by denomination.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/payment-statistics" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "spi_pix_liquidados"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ano_mes` | string | No | First month yyyyMM (inclusive); required by `meios_pagamento_mensal`, which returns that month and the later ones newest first. Pattern: ^[0-9]{6}$. |
| `dataset` | string | Yes | Dataset. |
| `skip` | number | No | Rows to skip; only `dinheiro_em_circulacao` accepts a non-zero value (SPI and MPV answer 500 to $skip). |
| `top` | number | No | Top. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 100,
  "entity": "PixLiquidadosAtual",
  "next_skip": null,
  "observed_at_ms": 1798474797923,
  "rows": [
    {
      "CanalPrimario": 172947391,
      "CanalSecundario": 587385,
      "Data": "2026-12-27",
      "Media": 124.22,
      "Quantidade": 173534776,
      "Total": 21556401.79,
      "ValorCanalPrimario": 21191120.02,
      "ValorCanalSecundario": 365281.77
    }
  ],
  "servico": "SPI",
  "skip": 0,
  "top": 100,
  "url": "https://olinda.bcb.gov.br/olinda/servico/SPI/versao/v1/odata/PixLiquidadosAtual?$orderby=Data%20desc&$top=100&$format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of records returned in the current response page. |
| `entity` | Name of the target data entity queried, such as PixLiquidadosAtual. |
| `servico` | Name of the underlying service category, such as SPI. |
| `rows[].Data` | Settlement date in YYYY-MM-DD format. |
| `rows[].Quantidade` | Total count of transactions settled on that date. |
| `rows[].Total` | Total value of settled transactions in thousands of BRL. |
| `rows[].Media` | Average ticket value per transaction in BRL. |
| `rows[].CanalPrimario` | Number of transactions settled via the primary communication channel. |
| `rows[].ValorCanalPrimario` | Total transaction value processed through the primary channel in thousands of BRL. |

### Notes

- Pagination via `skip` is only supported on `dinheiro_em_circulacao`; other datasets return server errors if `skip` is greater than 0, requiring users to increase `top` (up to 1000) to fetch more rows.
- The `ano_mes` parameter is required when querying `meios_pagamento_mensal` and must follow the six-digit `yyyyMM` format.
- For related data feeds from the central bank, refer to [bcb-gov-br/pix-statistics](pix-statistics.md) and [bcb-gov-br/sgs-series](sgs-series.md).
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/payment-statistics.json`](../../../catalog/models/bcb-gov-br/payment-statistics.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/payment-statistics
