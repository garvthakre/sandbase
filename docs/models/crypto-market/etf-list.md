# Crypto Market ETF Listings API: pricing, parameters and code examples

`crypto-market/etf-list` · data API · Crypto Market · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/crypto-market.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=crypto-market%2Fetf-list#inspect)

**Price:** $0.045 per run in this example (actual price may vary) · **Modes:** sync

List Bitcoin and Ethereum exchange-traded funds with metrics including price, assets under management, trading volume, and fees. Filter funds by asset category.

## Pricing

- Depends on parameters ().

| parameters | USD |
|---|---|
| defaults | 0.045 |

Formula: `(output.data?.refund?.status ?? output.body?.refund?.status ?? "") == "succeeded" ? 0.0 : (0.045)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=crypto-market%2Fetf-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=crypto-market%2Fetf-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "crypto-market/etf-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('crypto-market/etf-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("crypto-market/etf-list", {});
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
	result, err := c.Run(ctx, "crypto-market/etf-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/crypto-market/etf-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | integer |  | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or…  |
| `category` | string |  | Which funds: btc (default) or eth.  |

## Details

This endpoint returns market data for cryptocurrency exchange-traded funds, covering asset sizes, market prices, trading activity, and net asset value variances. Requests accept an asset category filter and an optional limit to constrain the number of returned records. The output provides ranked fund records alongside collection timestamps.

### Use cases

- Track aggregate assets under management across spot Bitcoin funds.
- Monitor premiums and discounts to net asset value for Ethereum funds.
- Compare annual expense ratios across different fund providers.
- Analyze daily trading volume rankings to evaluate secondary market liquidity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/crypto-market/etf-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Which funds: btc (default) or eth. |
| `limit` | integer | No | Positive integer (≥1): the maximum number of results to return; omit it to get every result from this call. Setting it only trims the response to at most this many and never fetches more; billing is the same with or without limit, whatever the value. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "action": "etf_list",
  "count": 20,
  "platform": "crypto_market",
  "results": [
    {
      "aum_usd": 33169282672.08,
      "collected_at": "2026-12-27T18:13:36+00:00",
      "country_code": "us",
      "etf_category": "BTC",
      "etf_type": "Spot",
      "market_cap_usd": 35357668000,
      "name": "iShares Bitcoin Trust",
      "net_fee_pct": 0.25,
      "platform": "crypto_market",
      "premium_discount_pct": -0.18,
      "price_usd": 28.1,
      "rank": 1,
      "ticker": "IBIT",
      "volume_usd": 1862274092.3016
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].ticker` | Trading ticker symbol for the fund on its listing exchange. |
| `results[].name` | Full name of the fund. |
| `results[].rank` | Ordinal position of the fund based on total assets under management. |
| `results[].aum_usd` | Total assets under management in US dollars. |
| `results[].price_usd` | Latest recorded share price in US dollars. |
| `results[].volume_usd` | Recorded trading volume in US dollars. |
| `results[].premium_discount_pct` | Percentage deviation of the market price from the underlying net asset value. |
| `results[].net_fee_pct` | Annual sponsor management fee expressed as a percentage. |

### Notes

- The category parameter accepts either btc or eth, defaulting to btc when omitted.
- The limit parameter accepts an integer of 1 or greater to restrict the number of entries returned.
- Omitting the limit parameter returns every fund matching the selected category.

### Pricing

$0.045 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/crypto-market/etf-list.json`](../../../catalog/models/crypto-market/etf-list.json) · Store page: https://www.sandbase.ai/model/crypto-market/etf-list
