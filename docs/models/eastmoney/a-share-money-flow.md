# Eastmoney A-share market data A Share Money Flow API: pricing, parameters and code examples

`eastmoney/a-share-money-flow` · data API · Eastmoney A-share market data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-a-share-market-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=eastmoney%2Fa-share-money-flow#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Where money moved in a Chinese stock: main-force or institutional net inflow, big-order versus retail flow by day, for a code such as 600519 or 000938.SZ.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=eastmoney%2Fa-share-money-flow#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=eastmoney%2Fa-share-money-flow#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eastmoney/a-share-money-flow", "symbol": "000158.SZ"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('eastmoney/a-share-money-flow', {'symbol': '000158.SZ'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("eastmoney/a-share-money-flow", {
  "symbol": "000158.SZ"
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
	result, err := c.Run(ctx, "eastmoney/a-share-money-flow", sandbase.Params{
		"symbol": "000158.SZ",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/eastmoney/a-share-money-flow` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `days` | number |  | Trading days of daily flow, newest last; defaults to 20.  |
| `symbol` | string | yes | A-share code: 600519, 600519.SH, SH600519, sh600519, 000938.SZ or 920186.BJ. Bare codes map by prefix: 6/9 Shanghai, 0/2/3 Shenzhen, 92/8/4 Beijing.  |

## Details

This API returns historical and intraday daily money flow data for a single mainland China A-share stock, breaking down net inflows and turnover percentages across order sizes. It requires an A-share symbol and accepts an optional parameter to set the number of trading days returned.

### Use cases

- Track institutional or main-force capital accumulation and distribution trends over recent trading days.
- Compare net capital flows between retail traders (small orders) and large institutions (super-large and large orders).
- Monitor intraday live net capital inflows before the 15:00 market close to gauge daily institutional momentum.
- Combine daily order-size flows with price change percentages to identify divergence between volume and price movement.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/eastmoney/a-share-money-flow" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "000158.SZ"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `days` | number | No | Trading days of daily flow, newest last; defaults to 20. |
| `symbol` | string | Yes | A-share code: 600519, 600519.SH, SH600519, sh600519, 000938.SZ or 920186.BJ. Bare codes map by prefix: 6/9 Shanghai, 0/2/3 Shenzhen, 92/8/4 Beijing. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "000158",
  "days": [
    {
      "change_pct": 10,
      "close": 18.48,
      "date": "2026-12-01",
      "is_today": false,
      "large_net": -58291464,
      "large_pct": -21.35,
      "main_net": 177401096,
      "main_pct": 64.98,
      "medium_net": -81453981,
      "medium_pct": -29.84,
      "partial": false,
      "small_net": -95947106,
      "small_pct": -35.14,
      "super_large_net": 235692560,
      "super_large_pct": 86.33
    }
  ],
  "name": "常山北明",
  "observed_at_ms": 1798474905284,
  "secid": "0.000158",
  "source_url": "https://push2his.eastmoney.com/api/qt/stock/fflow/daykline/get?lmt=20&klt=101&secid=0.000158&fields1=f1,f2,f3,f7&fields2=f51,f52,f53,f54,f55,f56,f57,f58,f59,...",
  "symbol": "000158.SZ"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | The bare stock ticker code without exchange suffixes, represented as a string. |
| `name` | The Chinese company name corresponding to the requested stock symbol. |
| `days[].date` | The trading date for the record formatted as YYYY-MM-DD. |
| `days[].close` | The closing price or latest trading price of the stock in CNY. |
| `days[].change_pct` | The percentage change in stock price compared to the previous trading day's close. |
| `days[].main_net` | The net capital inflow from main-force orders (sum of super-large and large orders) in CNY. |
| `days[].main_pct` | Net main-force capital inflow expressed as a percentage of total turnover. |
| `days[].super_large_net` | The net capital inflow specifically from super-large orders in CNY. |
| `days[].small_net` | The net capital inflow from small retail orders in CNY. |
| `days[].partial` | Boolean flag indicating whether the day's record is incomplete and still updating during active market hours. |

### Notes

- Symbols accept bare numbers or exchange-tagged formats (such as 000158.SZ, SH600519, or 920186.BJ); bare codes are mapped automatically to Shanghai (6/9), Shenzhen (0/2/3), or Beijing (92/8/4).
- The `days` array defaults to 20 trading days sorted chronologically from oldest to newest; the current trading day's data updates continuously until market close at 15:00.
- Only Mainland China A-shares (Shanghai, Shenzhen, and Beijing) are supported; Hong Kong stocks and US-listed ADRs will not return data.
- For market-wide sentiment or momentum context, see [eastmoney/a-share-limit-pool](a-share-limit-pool.md) and [eastmoney/a-share-market-breadth](a-share-market-breadth.md).
- Data comes from Eastmoney A-share market data and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/eastmoney/a-share-money-flow.json`](../../../catalog/models/eastmoney/a-share-money-flow.json) · Store page: https://www.sandbase.ai/model/eastmoney/a-share-money-flow
