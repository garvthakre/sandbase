# Federal Reserve Bank of Rate History API: pricing, parameters and code examples

`newyorkfed/rate-history` · data API · Federal Reserve Bank of · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-bank-of.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=newyorkfed%2Frate-history#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching a time series of recent SOFR, EFFR, or OBFR daily rates and transaction volumes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=newyorkfed%2Frate-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=newyorkfed%2Frate-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "newyorkfed/rate-history", "rate_type": "SOFR"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('newyorkfed/rate-history', {'rate_type': 'SOFR'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("newyorkfed/rate-history", {
  "rate_type": "SOFR"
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
	result, err := c.Run(ctx, "newyorkfed/rate-history", sandbase.Params{
		"rate_type": "SOFR",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/newyorkfed/rate-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Number of most recent observations to return (default 10, max 100).  |
| `rate_type` | string | yes | Reference rate identifier (e.g. SOFR, EFFR, OBFR).  |

## Details

This API returns the most recent published daily observations for a selected New York Fed reference rate, including percentile distributions and transaction volumes. It requires a reference rate identifier such as SOFR, EFFR, or OBFR, and optionally accepts a limit on the number of observations to retrieve.

### Use cases

- Tracking recent daily fluctuations in the Secured Overnight Financing Rate (SOFR).
- Analyzing underlying transaction volume trends across overnight funding markets.
- Evaluating daily rate dispersion using the 1st, 25th, 75th, and 99th percentiles.
- Auditing historical Effective Federal Funds Rate (EFFR) fixes for trade settlement.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/newyorkfed/rate-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rate_type": "SOFR"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Number of most recent observations to return (default 10, max 100). |
| `rate_type` | string | Yes | Reference rate identifier (e.g. SOFR, EFFR, OBFR). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "average_180d": null,
      "average_30d": null,
      "average_90d": null,
      "effective_date": "2026-12-24",
      "index": null,
      "percent_rate": 4.22,
      "percentile_1": 4.12,
      "percentile_25": 4.2,
      "percentile_75": 4.27,
      "percentile_99": 4.3,
      "rate_type": "SOFR",
      "target_rate_from": null,
      "target_rate_to": null,
      "volume_billions": 3244
    }
  ],
  "rate_type": "SOFR",
  "source_url": "https://markets.newyorkfed.org/api/rates/secured/sofr/last/10.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of observation records returned in the response. |
| `rate_type` | The reference rate identifier for the returned series, such as SOFR or EFFR. |
| `items[].effective_date` | The date the published rate applies to, formatted as YYYY-MM-DD. |
| `items[].percent_rate` | The published benchmark rate expressed as an annual percentage. |
| `items[].volume_billions` | The total volume of underlying transactions associated with the rate calculation, reported in billions of USD. |
| `items[].percentile_1` | The interest rate percentage at the 1st percentile of the underlying transaction distribution. |
| `items[].percentile_25` | The interest rate percentage at the 25th percentile of the underlying transaction distribution. |
| `items[].percentile_75` | The interest rate percentage at the 75th percentile of the underlying transaction distribution. |
| `items[].percentile_99` | The interest rate percentage at the 99th percentile of the underlying transaction distribution. |
| `source_url` | The direct URL to the source data endpoint at the Federal Reserve Bank of New York. |

### Notes

- The limit parameter controls how many observations are returned; it defaults to 10 and cannot exceed 100.
- Supported rate identifiers include SOFR, SOFRAI, EFFR, OBFR, TGCR, and BGCR.
- Certain fields, such as rolling averages and target rate bands, may return null depending on the selected rate type and observation date.
- To retrieve current snapshot values across all benchmarks in a single query, use [newyorkfed/latest-rates](latest-rates.md).
- Data comes from Federal Reserve Bank of and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/newyorkfed/rate-history.json`](../../../catalog/models/newyorkfed/rate-history.json) · Store page: https://www.sandbase.ai/model/newyorkfed/rate-history
