# Banco Central do Brasil open data Focus Expectations API: pricing, parameters and code examples

`bcb-gov-br/focus-expectations` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Ffocus-expectations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Market consensus for inflation, policy rate, GDP or FX by reference month/year or Copom meeting.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Ffocus-expectations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Ffocus-expectations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/focus-expectations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/focus-expectations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/focus-expectations", {});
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
	result, err := c.Run(ctx, "bcb-gov-br/focus-expectations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/focus-expectations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `top` | number |  | Top.  |
| `data` | string |  | Exact survey date (`Data`), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `skip` | number |  | Skip.  |
| `reuniao` | string |  | Copom meeting on the Selic sets, e.g. R6/2028. Pattern: ^R[0-9]/[0-9]{4}$.  |
| `indicador` | string |  | Exact `Indicador` value, e.g. IPCA, Selic, PIB Total, Câmbio.  |
| `entity_set` | string |  | Olinda Expectativas entity set.  |
| `base_calculo` | number |  | 0: all respondents; 1: respondents of the last 30 days.  |
| `data_referencia` | string |  | Exact `DataReferencia` value: MM/yyyy on monthly sets, yyyy on annual sets, Q/yyyy on quarterly sets.  |

## Details

Returns Banco Central do Brasil Focus survey market expectations for macroeconomic indicators including IPCA, Selic, GDP, and exchange rates. Queries are directed to specific OData entity sets representing monthly, annual, quarterly, or meeting-specific projections. You can filter by indicator, survey date, reference timeframe, Copom meeting code, and respondent cohort.

### Use cases

- Tracking median market consensus for IPCA inflation across upcoming months and years.
- Evaluating interest rate trajectory expectations for specific Copom monetary policy meetings.
- Measuring forecast dispersion by comparing the mean, median, standard deviation, and minimum/maximum bounds for GDP.
- Comparing broad market projections against recent forecasts submitted within the last 30 days.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/focus-expectations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `base_calculo` | number | No | 0: all respondents; 1: respondents of the last 30 days. |
| `data` | string | No | Exact survey date (`Data`), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `data_referencia` | string | No | Exact `DataReferencia` value: MM/yyyy on monthly sets, yyyy on annual sets, Q/yyyy on quarterly sets. |
| `entity_set` | string | No | Olinda Expectativas entity set. |
| `indicador` | string | No | Exact `Indicador` value, e.g. IPCA, Selic, PIB Total, Câmbio. |
| `reuniao` | string | No | Copom meeting on the Selic sets, e.g. R6/2028. Pattern: ^R[0-9]/[0-9]{4}$. |
| `skip` | number | No | Skip. |
| `top` | number | No | Top. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "entity": "ExpectativaMercadoMensais",
  "next_skip": 50,
  "observed_at_ms": 1798474797087,
  "rows": [
    {
      "Data": "2026-12-24",
      "DataReferencia": "12/2028",
      "DesvioPadrao": 0.1682,
      "Indicador": "IPCA",
      "Maximo": 0.7537,
      "Media": 0.4562,
      "Mediana": 0.4796,
      "Minimo": -0.5272,
      "baseCalculo": 1,
      "numeroRespondentes": 75
    }
  ],
  "servico": "Expectativas",
  "skip": 0,
  "top": 50,
  "url": "https://olinda.bcb.gov.br/olinda/servico/Expectativas/versao/v1/odata/ExpectativaMercadoMensais?$orderby=Data%20desc&$top=50&$skip=0&$format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of forecast records returned in the current response page. |
| `next_skip` | The pagination offset value to pass into the next request's skip parameter. |
| `rows[].Data` | Date the Focus survey was published, formatted as YYYY-MM-DD. |
| `rows[].DataReferencia` | Reference target period for the forecast, formatted as MM/yyyy for monthly sets or yyyy for annual sets. |
| `rows[].Indicador` | Name of the surveyed economic indicator, such as IPCA or IPCA Livres. |
| `rows[].Media` | Mean average value of submitted market expectations. |
| `rows[].Mediana` | Median expectation value across participating market institutions. |
| `rows[].DesvioPadrao` | Standard deviation among respondent estimates. |
| `rows[].numeroRespondentes` | Total count of financial institutions and analysts who submitted forecasts. |
| `rows[].baseCalculo` | Respondent calculation base, where 0 includes all participants and 1 restricts calculations to updates from the last 30 days. |

### Notes

- Results are ordered with the newest survey date (Data) first and paginated using top and skip parameters.
- Format for data_referencia varies by entity_set: MM/yyyy for monthly expectations, yyyy for annual, and Q/yyyy for quarterly.
- The reuniao parameter applies only to Selic meeting entity sets and must follow the format R[0-9]/[0-9]{4} (e.g., R6/2028).
- To access realized historical macroeconomic time series rather than market expectations, use [bcb-gov-br/sgs-series](sgs-series.md).
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/focus-expectations.json`](../../../catalog/models/bcb-gov-br/focus-expectations.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/focus-expectations
