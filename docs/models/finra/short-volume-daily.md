# FINRA bond, equity short Volume Daily API: pricing, parameters and code examples

`finra/short-volume-daily` · data API · FINRA bond, equity short · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finra-bond-equity-short.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finra%2Fshort-volume-daily#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get FINRA Reg SHO daily short sale volumes, ratios, and facility breakdowns for any equity symbol with optional date range filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fshort-volume-daily#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fshort-volume-daily#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finra/short-volume-daily", "symbol": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finra/short-volume-daily', {'symbol': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finra/short-volume-daily", {
  "symbol": "AAPL"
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
	result, err := c.Run(ctx, "finra/short-volume-daily", sandbase.Params{
		"symbol": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finra/short-volume-daily` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | Equity ticker, e.g. AAPL. Class shares may be written BRK.B, BRK/B or BRK-B. Pattern: ^[A-Za-z0-9][A-Za-z0-9./ -]*$.  |
| `end_date` | string |  | YYYY-MM-DD; default today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | YYYY-MM-DD; default 30 days before end_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns FINRA Reg SHO daily short sale volume and ratios for a single equity symbol, aggregated across FINRA off-exchange trade reporting facilities. Results are ordered newest first and include breakdowns by reporting facility for each trading day. It requires a stock symbol and accepts optional start and end dates.

### Use cases

- Track changes in daily off-exchange short sale volume for a specific stock over the past month.
- Calculate the proportion of daily off-exchange trading attributable to short sales using the short ratio.
- Identify which trade reporting facility handled the majority of off-exchange short volume on a given date.
- Monitor daily short-exempt volume spikes to identify market-maker hedging activity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finra/short-volume-daily" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | YYYY-MM-DD; default today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `start_date` | string | No | YYYY-MM-DD; default 30 days before end_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `symbol` | string | Yes | Equity ticker, e.g. AAPL. Class shares may be written BRK.B, BRK/B or BRK-B. Pattern: ^[A-Za-z0-9][A-Za-z0-9./ -]*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "day_count": 19,
  "days": [
    {
      "facilities": [
        {
          "facility": "NCTRF",
          "market_code": "B",
          "short_exempt_volume": 0,
          "short_volume": 10835,
          "total_volume": 27584.952617
        }
      ],
      "short_exempt_volume": 12224,
      "short_ratio": 0.575,
      "short_volume": 3206035.322443,
      "total_volume": 5575382.560702,
      "trade_date": "2026-12-24"
    }
  ],
  "end_date": "2026-12-28",
  "facility_rows": 57,
  "observed_at_ms": 1798474728270,
  "source": "otcMarket/regShoDaily",
  "start_date": "2026-11-28",
  "symbol": "AAPL",
  "url": "https://www.finra.org/finra-data/browse-catalog/short-sale-volume-data/daily-short-sale-volume-files"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | The equity ticker symbol requested, such as AAPL. |
| `day_count` | The total number of trading days returned in the response window. |
| `days[].trade_date` | The settlement or trade date for the volume records, formatted as YYYY-MM-DD. |
| `days[].short_volume` | The total number of shares sold short off-exchange across all reporting facilities on this trade date. |
| `days[].short_exempt_volume` | The total number of shares sold short under Reg SHO exemptions across all reporting facilities on this date. |
| `days[].total_volume` | The total reported off-exchange share volume for the symbol on this trade date. |
| `days[].short_ratio` | The daily ratio of short volume to total reported off-exchange volume, expressed as a decimal. |
| `days[].facilities[].facility` | The identifier of the specific trade reporting facility, such as NCTRF, NQTRF, or NYTRF. |
| `days[].facilities[].market_code` | A single-letter market code representing the reporting venue. |
| `days[].facilities[].short_volume` | The number of shares sold short reported through this specific facility on the trade date. |

### Notes

- Date parameters must use the YYYY-MM-DD format; by default, end_date is today (UTC) and start_date is 30 days prior.
- This endpoint covers only off-exchange trades reported through FINRA TRFs and the ORF, excluding on-exchange trading volume.
- Data availability is typically limited to roughly the trailing 12 months.
- To view bi-monthly consolidated settlement positions instead of daily trade volume, use [finra/short-interest](short-interest.md).
- Data comes from FINRA bond, equity short and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finra/short-volume-daily.json`](../../../catalog/models/finra/short-volume-daily.json) · Store page: https://www.sandbase.ai/model/finra/short-volume-daily
