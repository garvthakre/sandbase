# Eastmoney A-share market data A Share Market Breadth API: pricing, parameters and code examples

`eastmoney/a-share-market-breadth` · data API · Eastmoney A-share market data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/eastmoney-a-share-market-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=eastmoney%2Fa-share-market-breadth#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

How the Chinese stock market is doing today: how many A-shares rose or fell, how many hit limit-up or limit-down, the up/down distribution.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=eastmoney%2Fa-share-market-breadth#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=eastmoney%2Fa-share-market-breadth#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "eastmoney/a-share-market-breadth"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('eastmoney/a-share-market-breadth', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("eastmoney/a-share-market-breadth", {});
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
	result, err := c.Run(ctx, "eastmoney/a-share-market-breadth", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/eastmoney/a-share-market-breadth` with the body above minus `model`.

## Details

This API returns market breadth metrics for Mainland China A-shares across the Shanghai, Shenzhen, and Beijing stock exchanges for the latest trading session. It provides counts of advancing, declining, and unchanged stocks, daily price limit counts, and a distribution histogram across percentage change buckets. The endpoint requires no input parameters and always serves data for the most recent session.

### Use cases

- Assess intraday market sentiment across Chinese equities by comparing advancing versus declining stock counts.
- Monitor extreme market volatility by tracking the frequency of limit-up, limit-down, and broken limit-up events.
- Render distribution histograms of market performance grouped into integer percentage change bands.
- Display current trading session overview statistics on market summary dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/eastmoney/a-share-market-breadth" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "advancing": 1932,
  "broken_limit_up_count": 16,
  "declining": 3272,
  "distribution": [
    {
      "change_pct_bucket": -11,
      "count": 46
    }
  ],
  "limit_down": 46,
  "limit_down_pool_count": 46,
  "limit_up": 44,
  "limit_up_pool_count": 44,
  "observed_at_ms": 1798474907372,
  "source_url": "https://push2ex.eastmoney.com/getTopicZDFenBu?ut=7eea3edcaed734bea9cbfc24409ed989&dpt=wz.ztzt",
  "total": 5384,
  "trade_date": "2026-12-28",
  "unchanged": 180
}
```

### Response fields

| Field | Meaning |
|---|---|
| `advancing` | Count of stocks trading higher than their previous closing price. |
| `declining` | Count of stocks trading lower than their previous closing price. |
| `unchanged` | Count of stocks trading flat relative to their previous closing price. |
| `total` | Total count of active A-share stocks included in the market breadth calculation. |
| `limit_up` | Count of stocks currently trading at their maximum allowable daily price ceiling. |
| `limit_down` | Count of stocks currently trading at their minimum allowable daily price floor. |
| `broken_limit_up_count` | Count of stocks that touched their upper price limit during the session but later fell below it. |
| `distribution[].change_pct_bucket` | Integer percentage change range, ranging from -10 to 10 for standard percentage bands, with 11 representing limit-up and -11 representing limit-down. |
| `distribution[].count` | Number of stocks falling within the specified percentage change bucket. |
| `trade_date` | The trading date of the returned data, formatted as YYYY-MM-DD. |

### Notes

- Requests take an empty JSON body and do not accept date parameters; historical dates cannot be queried.
- Data covers Mainland China A-shares listed on the Shanghai, Shenzhen, and Beijing exchanges only, excluding Hong Kong listings and US-listed ADRs.
- To retrieve individual stock listings that hit daily ceiling or floor thresholds, query [eastmoney/a-share-limit-pool](a-share-limit-pool.md).
- Data comes from Eastmoney A-share market data and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/eastmoney/a-share-market-breadth.json`](../../../catalog/models/eastmoney/a-share-market-breadth.json) · Store page: https://www.sandbase.ai/model/eastmoney/a-share-market-breadth
