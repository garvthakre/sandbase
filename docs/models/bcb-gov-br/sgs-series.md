# Banco Central do Brasil open data Sgs Series API: pricing, parameters and code examples

`bcb-gov-br/sgs-series` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fsgs-series#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get the numbers for a known SGS code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fsgs-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fsgs-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/sgs-series", "codigo": "433"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/sgs-series', {'codigo': '433'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/sgs-series", {
  "codigo": "433"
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
	result, err := c.Run(ctx, "bcb-gov-br/sgs-series", sandbase.Params{
		"codigo": "433",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/sgs-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `codigo` | string | yes | SGS series code (e.g. 432), or a pasted https://api.bcb.gov.br/dados/serie/bcdata.sgs.<code>/... URL; the URL's own `/ultimos/N` or `dataInicial`/`dataFinal` apply unless `ultimos`/`data_inicial`/`data_final` are given.  |
| `ultimos` | number |  | Return only the last N observations (server maximum 20). Mutually exclusive with the date window.  |
| `data_final` | string |  | Last observation date (inclusive), YYYY-MM-DD. Defaults to today on the server. At most 10 years after `data_inicial`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `data_inicial` | string |  | First observation date (inclusive), YYYY-MM-DD. Required by the server for daily series. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

Returns time-series observations from the Banco Central do Brasil (BCB) Sistema Gerenciador de Séries Temporais (SGS) system. Requests require an SGS series code (`codigo`) alongside either a recent record count (`ultimos`) or an inclusive date range (`data_inicial` and `data_final`). Monthly and lower-frequency series return their complete historical record if no range or count is provided.

### Use cases

- Track the latest Brazilian benchmark interest rate target (Selic) or CDI rates.
- Retrieve historical inflation index values such as monthly IPCA or IGP-M for contract adjustments.
- Monitor daily USD/BRL PTAX exchange rates over specific historical date windows.
- Pull economic activity indicators like the IBC-Br index for macroeconomic analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/sgs-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"codigo": "433", "ultimos": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `codigo` | string | Yes | SGS series code (e.g. 432), or a pasted https://api.bcb.gov.br/dados/serie/bcdata.sgs.<code>/... URL; the URL's own `/ultimos/N` or `dataInicial`/`dataFinal` apply unless `ultimos`/`data_inicial`/`data_final` are given. |
| `data_final` | string | No | Last observation date (inclusive), YYYY-MM-DD. Defaults to today on the server. At most 10 years after `data_inicial`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `data_inicial` | string | No | First observation date (inclusive), YYYY-MM-DD. Required by the server for daily series. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `ultimos` | number | No | Return only the last N observations (server maximum 20). Mutually exclusive with the date window. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "codigo": 433,
  "count": 10,
  "data_final": null,
  "data_inicial": null,
  "observations": [
    {
      "data": "01/02/2026",
      "date": "2026-02-01",
      "valor": "0.70",
      "value": 0.7
    }
  ],
  "observed_at_ms": 1798477729550,
  "ultimos": 10,
  "url": "https://api.bcb.gov.br/dados/serie/bcdata.sgs.433/dados/ultimos/10?formato=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `codigo` | The numeric identifier of the requested SGS time series. |
| `count` | The total number of observation records returned in the response array. |
| `data_final` | The end date of the requested observation window in YYYY-MM-DD format, or null when using the 'ultimos' parameter. |
| `data_inicial` | The start date of the requested observation window in YYYY-MM-DD format, or null when using the 'ultimos' parameter. |
| `observations[].data` | The observation date represented in Brazilian DD/MM/YYYY string format. |
| `observations[].date` | The observation date normalized to ISO 8601 YYYY-MM-DD format. |
| `observations[].valor` | The raw observation value as a decimal string returned by the upstream registry. |
| `observations[].value` | The observation value parsed as a numeric float, or null if the original string is non-numeric. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the observation batch was retrieved. |
| `url` | The canonical upstream BCB URL used to fetch the time series data. |

### Notes

- The `ultimos` parameter accepts an integer between 1 and 20 and cannot be combined with `data_inicial` or `data_final`.
- Daily series require `data_inicial` and enforce a maximum window size of 10 years between `data_inicial` and `data_final`.
- To locate specific series codes by keyword or category, query [bcb-gov-br/datasets-search](datasets-search.md) to inspect the `codigo_sgs` metadata field.
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/sgs-series.json`](../../../catalog/models/bcb-gov-br/sgs-series.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/sgs-series
