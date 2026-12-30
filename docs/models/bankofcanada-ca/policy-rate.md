# Bank of Canada Policy Rate API: pricing, parameters and code examples

`bankofcanada-ca/policy-rate` · data API · Bank of Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bank-of-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bankofcanada-ca%2Fpolicy-rate#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull Bank of Canada target overnight policy rates, rate adjustment history, and announced rate decisions by optional date and start date parameters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fpolicy-rate#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bankofcanada-ca%2Fpolicy-rate#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bankofcanada-ca/policy-rate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bankofcanada-ca/policy-rate', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bankofcanada-ca/policy-rate", {});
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
	result, err := c.Run(ctx, "bankofcanada-ca/policy-rate", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bankofcanada-ca/policy-rate` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | As-of date, YYYY-MM-DD. The rate in effect on it is the latest business-day observation on or before it. Default: the latest published. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | Start of the change history, YYYY-MM-DD. Default: three years before date (or the last three years). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns the Bank of Canada policy interest rate (target for the overnight rate, series V39079), including the effective rate for a target date and a history of rate adjustments. It also surfaces newly announced rate decisions captured from press releases before they appear in the official daily series. All request parameters are optional, defaulting to the latest published business-day rate and a three-year lookback window.

### Use cases

- Check the current Bank of Canada target overnight rate and the details of the most recent rate move.
- Retrieve the effective policy interest rate on a specific historical date for financial modeling or quarterly reporting.
- Track central bank rate hikes and cuts over a custom date range, measured in basis points.
- Detect newly announced policy rate changes before they take effect and appear in standard series observations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bankofcanada-ca/policy-rate" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | As-of date, YYYY-MM-DD. The rate in effect on it is the latest business-day observation on or before it. Default: the latest published. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `start_date` | string | No | Start of the change history, YYYY-MM-DD. Default: three years before date (or the last three years). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announced_change": null,
  "as_of": "2026-12-23",
  "attribution": "Source: Bank of Canada",
  "changes": [
    {
      "change_bps": 25,
      "date": "2026-12-10",
      "previous_rate_percent": 2.5,
      "rate_percent": 2.75
    }
  ],
  "history": {
    "end_date": "2026-12-23",
    "observation_count": 775,
    "start_date": "2023-12-28"
  },
  "label": "Target for the overnight rate (business daily)",
  "last_change": {
    "change_bps": 25,
    "date": "2026-12-10",
    "previous_rate_percent": 2.5,
    "rate_percent": 2.75
  },
  "note": "The policy interest rate is the Bank of Canada's target for the overnight rate (Valet series V39079, business daily). The rate in effect on a date is the lat...",
  "observation_date": "2026-12-23",
  "observed_at_ms": 1798474916984,
  "rate_percent": 2.75,
  "series": "V39079",
  "source_url": "https://www.bankofcanada.ca/valet/observations/V39079/json?recent_years=3",
  "terms_url": "https://www.bankofcanada.ca/terms/",
  "unit": "Percent"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rate_percent` | The policy rate in effect on the target date, expressed as an annual percentage. |
| `observation_date` | The date of the observation associated with the returned rate, formatted as YYYY-MM-DD. |
| `announced_change` | Details of an announced rate decision not yet reflected in the daily time series, or null if there is no pending change. |
| `last_change.change_bps` | The size and direction of the most recent rate adjustment, expressed in basis points. |
| `last_change.date` | The effective date of the most recent rate adjustment, formatted as YYYY-MM-DD. |
| `changes[].change_bps` | The net adjustment in policy rate for a specific historical move, in basis points. |
| `changes[].rate_percent` | The new target policy rate established by the adjustment, expressed as a percentage. |
| `history.observation_count` | The total number of business-day observations evaluated within the change history window. |

### Notes

- Date parameters `date` and `start_date` require the `YYYY-MM-DD` format; historical observations are available back to 1992.
- If a requested date falls on a weekend or holiday, the API returns the rate from the most recent preceding business day.
- To retrieve raw daily observation data or other macroeconomic indicators, use [bankofcanada-ca/observations](observations.md), or consult [bankofcanada-ca/rate-announcements](rate-announcements.md) for monetary policy schedules.
- Data comes from Bank of Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bankofcanada-ca/policy-rate.json`](../../../catalog/models/bankofcanada-ca/policy-rate.json) · Store page: https://www.sandbase.ai/model/bankofcanada-ca/policy-rate
