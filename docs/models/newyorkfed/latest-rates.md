# Federal Reserve Bank of Latest Rates API: pricing, parameters and code examples

`newyorkfed/latest-rates` · data API · Federal Reserve Bank of · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-bank-of.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=newyorkfed%2Flatest-rates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking current US benchmark overnight funding rates (SOFR, Effective Federal Funds Rate, OBFR) and volumes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=newyorkfed%2Flatest-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=newyorkfed%2Flatest-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "newyorkfed/latest-rates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('newyorkfed/latest-rates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("newyorkfed/latest-rates", {});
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
	result, err := c.Run(ctx, "newyorkfed/latest-rates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/newyorkfed/latest-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rate_type` | string |  | Optional filter for a single reference rate type.  |

## Details

This API returns the latest published benchmark overnight reference rates and index averages from the Federal Reserve Bank of New York, including EFFR, OBFR, and SOFR. It accepts an optional rate type filter to narrow the response to a specific rate series. If no parameters are provided, it returns all currently published rates.

### Use cases

- Monitor the latest Effective Federal Funds Rate (EFFR) against the Federal Reserve's target range.
- Track published SOFR index values and 30-, 90-, and 180-day moving averages for interest rate calculations.
- Check daily transaction volumes across overnight funding markets in billions of dollars.
- Retrieve percentile distribution breakdowns for key money market reference rates like OBFR and EFFR.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/newyorkfed/latest-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `rate_type` | string | No | Optional filter for a single reference rate type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "items": [
    {
      "average_180d": 3.85069,
      "average_30d": 4.09214,
      "average_90d": 3.98539,
      "effective_date": "2026-12-28",
      "index": 1.27328209,
      "percent_rate": null,
      "percentile_1": null,
      "percentile_25": null,
      "percentile_75": null,
      "percentile_99": null,
      "rate_type": "SOFRAI",
      "target_rate_from": null,
      "target_rate_to": null,
      "volume_billions": null
    }
  ],
  "source_url": "https://markets.newyorkfed.org/api/rates/all/latest.json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of rate entries returned in the items array. |
| `items[].rate_type` | The identifier for the reference rate or index, such as SOFRAI, EFFR, or OBFR. |
| `items[].effective_date` | The date for which the reported rate or index applies, formatted as YYYY-MM-DD. |
| `items[].percent_rate` | The reported benchmark interest rate expressed as a percentage. |
| `items[].volume_billions` | Total transaction volume underlying the rate calculation, reported in billions of US dollars. |
| `items[].target_rate_from` | The lower bound of the Federal Open Market Committee target range as a percentage, if applicable. |
| `items[].target_rate_to` | The upper bound of the Federal Open Market Committee target range as a percentage, if applicable. |
| `items[].average_30d` | The 30-day compounded average rate as a percentage, primarily populated for index types like SOFRAI. |
| `items[].percentile_25` | The 25th percentile rate of the underlying transaction distribution expressed as a percentage. |
| `source_url` | The official Federal Reserve Bank of New York endpoint URL providing the data. |

### Notes

- The optional `rate_type` parameter accepts values such as SOFR, SOFRAI, EFFR, OBFR, TGCR, or BGCR.
- Fields such as `percent_rate`, `volume_billions`, and target range bounds are null for index series like SOFRAI, which instead populate moving averages and index values.
- For historical observations and time series data beyond the latest rates, use [newyorkfed/rate-history](rate-history.md).
- Data comes from Federal Reserve Bank of and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/newyorkfed/latest-rates.json`](../../../catalog/models/newyorkfed/latest-rates.json) · Store page: https://www.sandbase.ai/model/newyorkfed/latest-rates
