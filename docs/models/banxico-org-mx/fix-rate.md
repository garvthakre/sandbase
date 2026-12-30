# Banco de México SIE statistics Fix Rate API: pricing, parameters and code examples

`banxico-org-mx/fix-rate` · data API · Banco de México SIE statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-de-m-xico-sie-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banxico-org-mx%2Ffix-rate#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Official USD/MXN reference rate for a date, a range or the latest day.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banxico-org-mx%2Ffix-rate#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banxico-org-mx%2Ffix-rate#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banxico-org-mx/fix-rate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banxico-org-mx/fix-rate', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banxico-org-mx/fix-rate", {});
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
	result, err := c.Run(ctx, "banxico-org-mx/fix-rate", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banxico-org-mx/fix-rate` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `last` | number |  | Return only the last N FIX values (of the window, when dates are given). Default 1 without dates.  |
| `end_date` | string |  | Last date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `language` | string |  | Language of the SIE metadata (title, frequency, unit, announcement). Default "es": some series have no English title, which is then null.  |
| `start_date` | string |  | First date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API retrieves Banco de México's official FIX USD/MXN exchange rate (series SF43718, based on determination date) dating back to 1991-11-12. By default, it returns the single most recently determined rate, but callers can request a historical range or a specific count using optional date filters and record limits.

### Use cases

- Retrieving the latest official USD to MXN FIX reference rate for daily valuation.
- Fetching historical FIX rates across a custom date range for financial modeling and backtesting.
- Converting foreign currency contractual obligations using the exact determination date rate.
- Verifying past exchange rates used for regulatory reporting and auditing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banxico-org-mx/fix-rate" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | Last date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `language` | string | No | Language of the SIE metadata (title, frequency, unit, announcement). Default "es": some series have no English title, which is then null. |
| `last` | number | No | Return only the last N FIX values (of the window, when dates are given). Default 1 without dates. |
| `start_date` | string | No | First date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcement": null,
  "attribution": "Fuente: Banco de México, Sistema de Información Económica (SIE)",
  "available_period": "12/11/1991 - 24/12/2026",
  "base": null,
  "count": 1,
  "data_type": "Tipo de Cambio",
  "end_date": null,
  "frequency": "Diaria",
  "information_type": "Niveles",
  "language": "es",
  "last": 1,
  "observations": [
    {
      "date": "2026-12-24",
      "value": 19.851
    }
  ],
  "observed_at_ms": 1798474951949,
  "series_id": "SF43718",
  "sie_url": "https://www.banxico.org.mx/SieInternet/",
  "start_date": null,
  "title": "Tipo de cambio Pesos por dólar E.U.A., Tipo de cambio para solventar obligaciones denominadas en moneda extranjera, Fecha de determinación (FIX)",
  "unit": "Pesos por Dólar",
  "url": "https://www.banxico.org.mx/SieInternet/consultarDirectorioInternetAction.do?accion=consultarSeries"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `series_id` | The unique SIE series identifier for the FIX determination exchange rate, which is SF43718. |
| `title` | The official descriptive title of the series in the requested language. |
| `unit` | The denomination unit for the values, typically Pesos por Dólar. |
| `frequency` | The reporting frequency of the series, such as Diaria (daily banking business days). |
| `count` | The total number of observation records returned in the response. |
| `observations[].date` | The determination date of the FIX exchange rate in YYYY-MM-DD format. |
| `observations[].value` | The determined exchange rate expressed as Mexican pesos per US dollar. |
| `available_period` | The full historical date span published for the series, formatted as DD/MM/YYYY - DD/MM/YYYY. |

### Notes

- Date parameters `start_date` and `end_date` require the `YYYY-MM-DD` format; periods with no business days or determinations return a `not_found` status.
- If no dates are provided, the API defaults to returning the most recent single rate (`last: 1`), which can be increased using the `last` parameter.
- For official DOF settlement publication dates instead of determination dates (series SF60653), use [banxico-org-mx/series](series.md).
- Data comes from Banco de México SIE statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banxico-org-mx/fix-rate.json`](../../../catalog/models/banxico-org-mx/fix-rate.json) · Store page: https://www.sandbase.ai/model/banxico-org-mx/fix-rate
