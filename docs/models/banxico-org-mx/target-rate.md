# Banco de México SIE statistics Target Rate API: pricing, parameters and code examples

`banxico-org-mx/target-rate` · data API · Banco de México SIE statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-de-m-xico-sie-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=banxico-org-mx%2Ftarget-rate#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Mexico's policy rate now, on a date, or its history of hikes and cuts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=banxico-org-mx%2Ftarget-rate#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=banxico-org-mx%2Ftarget-rate#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "banxico-org-mx/target-rate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('banxico-org-mx/target-rate', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("banxico-org-mx/target-rate", {});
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
	result, err := c.Run(ctx, "banxico-org-mx/target-rate", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/banxico-org-mx/target-rate` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end_date` | string |  | Last date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `language` | string |  | Language of the SIE metadata (title, frequency, unit, announcement). Default "es": some series have no English title, which is then null.  |
| `start_date` | string |  | First date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `include_daily` | boolean |  | Also return the daily target levels inside the window (default false).  |

## Details

This API provides Banco de México's target for the overnight interbank interest rate (tasa objetivo, series SF61745) since January 21, 2008. It returns the latest policy rate alongside a chronological list of interest rate changes, including basis point shifts and effective dates. All parameters are optional, allowing users to filter by date window and choose whether to include daily rate observations.

### Use cases

- Check Mexico's current central bank target interest rate.
- Track historical monetary policy changes, including rate hikes and cuts across specific date ranges.
- Analyze interest rate adjustments alongside basis point variations over time.
- Retrieve daily policy rate levels for economic modeling and financial time-series analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/banxico-org-mx/target-rate" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | Last date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `include_daily` | boolean | No | Also return the daily target levels inside the window (default false). |
| `language` | string | No | Language of the SIE metadata (title, frequency, unit, announcement). Default "es": some series have no English title, which is then null. |
| `start_date` | string | No | First date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcement": null,
  "attribution": "Fuente: Banco de México, Sistema de Información Económica (SIE)",
  "available_period": "21/01/2008 - 28/12/2026",
  "base": null,
  "data_type": "Porcentajes",
  "decision_count": 72,
  "decisions": [
    {
      "change_bp": 25,
      "direction": "increase",
      "effective_date": "2008-06-20",
      "previous_rate": 7.5,
      "rate": 7.75
    }
  ],
  "end_date": null,
  "frequency": "Diaria",
  "include_daily": false,
  "information_type": "Niveles",
  "language": "es",
  "latest": {
    "date": "2026-12-28",
    "rate": 6.25
  },
  "observations": [],
  "observed_at_ms": 1798474951905,
  "series_id": "SF61745",
  "sie_url": "https://www.banxico.org.mx/SieInternet/",
  "start_date": null,
  "title": "Tasa objetivo",
  "unit": "Sin Unidad",
  "url": "https://www.banxico.org.mx/SieInternet/consultarDirectorioInternetAction.do?accion=consultarSeries"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `series_id` | The Banco de México Economic Information System (SIE) identifier for the series, returning 'SF61745'. |
| `title` | The name of the economic series, such as 'Tasa objetivo'. |
| `latest.date` | The date of the most recent recorded target rate in YYYY-MM-DD format. |
| `latest.rate` | The latest target policy interest rate expressed as a percentage. |
| `decision_count` | The total number of monetary policy rate adjustments returned in the decisions array. |
| `decisions[].effective_date` | The date the policy rate change took effect, formatted as YYYY-MM-DD. |
| `decisions[].rate` | The newly established target rate as a percentage. |
| `decisions[].previous_rate` | The target rate immediately prior to the adjustment, expressed as a percentage. |
| `decisions[].change_bp` | The magnitude of the rate adjustment measured in basis points. |
| `decisions[].direction` | The direction of the policy adjustment, such as 'increase' or 'decrease'. |

### Notes

- Dates for `start_date` and `end_date` must use the `YYYY-MM-DD` format.
- The `decisions` array will return empty if no policy rate adjustments occurred within the specified date window.
- The `effective_date` corresponds to the day the rate takes effect (typically the next business day after an announcement); for press releases and scheduled statement dates, see [banxico-org-mx/policy-announcements](policy-announcements.md).
- To retrieve full day-by-day target rate records instead of just rate changes, set `include_daily` to `true` to populate the `observations` array.
- Data comes from Banco de México SIE statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/banxico-org-mx/target-rate.json`](../../../catalog/models/banxico-org-mx/target-rate.json) · Store page: https://www.sandbase.ai/model/banxico-org-mx/target-rate
