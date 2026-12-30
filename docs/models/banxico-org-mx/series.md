# Banco de México SIE statistics Series API: pricing, parameters and code examples

`banxico-org-mx/series` · data API · Banco de México SIE statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-de-m-xico-sie-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banxico-org-mx%2Fseries#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Any Banxico SIE indicator by its series id (find ids in the SIE catalogue).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banxico-org-mx%2Fseries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banxico-org-mx%2Fseries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banxico-org-mx/series", "series_id": "SF43718"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banxico-org-mx/series', {'series_id': 'SF43718'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banxico-org-mx/series", {
  "series_id": "SF43718"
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
	result, err := c.Run(ctx, "banxico-org-mx/series", sandbase.Params{
		"series_id": "SF43718",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banxico-org-mx/series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `last` | number |  | Return only the last N observations (of the window, when dates are given). Default 1 without dates; all of the window with dates.  |
| `end_date` | string |  | Last date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `language` | string |  | Language of the SIE metadata (title, frequency, unit, announcement). Default "es": some series have no English title, which is then null.  |
| `series_id` | string | yes | SIE series id (e.g. SF43718, SP1; case-insensitive), or a pasted SIE URL carrying it (s=, series=, idSerie= or a SIE API /series/<id> path).  |
| `start_date` | string |  | First date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns time series observations and descriptive metadata for economic indicators cataloged in Banco de México's Sistema de Información Económica (SIE). Requests require a SIE series ID, such as SF43718 for the USD/MXN FIX rate or SP1 for consumer prices. You can query the latest observation or define a specific date window using start and end dates.

### Use cases

- Tracking official USD/MXN exchange rates and DOF settlement values for financial accounting.
- Extracting historical interest rate series such as TIIE or CETES for risk modeling.
- Retrieving consumer price index (INPC) or investment unit (UDI) values for inflation adjustments.
- Monitoring macroeconomic indicators like international reserves and central bank liquidity positions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banxico-org-mx/series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"series_id": "SF43718"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | Last date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `language` | string | No | Language of the SIE metadata (title, frequency, unit, announcement). Default "es": some series have no English title, which is then null. |
| `last` | number | No | Return only the last N observations (of the window, when dates are given). Default 1 without dates; all of the window with dates. |
| `series_id` | string | Yes | SIE series id (e.g. SF43718, SP1; case-insensitive), or a pasted SIE URL carrying it (s=, series=, idSerie= or a SIE API /series/<id> path). |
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
  "observed_at_ms": 1798474951969,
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
| `series_id` | The SIE series identifier that was queried. |
| `title` | Full descriptive title of the series as cataloged by Banco de México. |
| `frequency` | Publication frequency of the indicator, such as daily or monthly. |
| `unit` | Unit of measurement for the observations, such as currency or index points. |
| `available_period` | Full date range spanning the total historical availability of the series in DD/MM/YYYY format. |
| `count` | Number of observation records returned in the current response. |
| `observations[].date` | Observation date formatted as YYYY-MM-DD. |
| `observations[].value` | Numeric value recorded for the indicator on the given date. |

### Notes

- Dates must be formatted as YYYY-MM-DD; non-business days and dates without published values are omitted from observations.
- If a series ID is invalid or a specified date range contains no data points, the API returns a not_found error.
- For specialized endpoints covering specific benchmarks, refer to [banxico-org-mx/fix-rate](fix-rate.md) or [banxico-org-mx/target-rate](target-rate.md).
- Data comes from Banco de México SIE statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banxico-org-mx/series.json`](../../../catalog/models/banxico-org-mx/series.json) · Store page: https://www.sandbase.ai/model/banxico-org-mx/series
