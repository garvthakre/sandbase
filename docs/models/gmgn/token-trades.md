# GMGN Token Trades API: pricing, parameters and code examples

`gmgn/token-trades` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Ftoken-trades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Trading activity and signals for a token: who is buying and selling, in what size.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftoken-trades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftoken-trades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/token-trades", "address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/token-trades', {'address_param': '9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/token-trades", {
  "address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"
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
	result, err := c.Run(ctx, "gmgn/token-trades", sandbase.Params{
		"address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/token-trades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `limit` | number |  | Trades per page (the site serves 50 per request; smaller pages continue from the last trade returned).  |
| `continuation` | string |  | Opaque cursor from a previous call's `next_continuation`; omit for the first page.  |
| `address_param` | string | yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}\|[1-9A-HJ-NP-Za-km-z]{32,44})$.  |

## Details

This API returns recent trades for a specific token, ordered newest first. It requires the token contract address and supports filtering across multiple blockchains. Each trade record includes execution prices, traded amounts, transaction hashes, and maker wallet labels.

### Use cases

- Monitoring incoming buy and sell transactions for a token in real time.
- Identifying automated bot interactions such as sandwich attacks and bundlers.
- Analyzing the transaction sizes and trade frequencies of active market participants.
- Evaluating realized profit and loss across recent selling wallets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/token-trades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}/[1-9A-HJ-NP-Za-km-z]{32,44})$. |
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `continuation` | string | No | Opaque cursor from a previous call's `next_continuation`; omit for the first page. |
| `limit` | number | No | Trades per page (the site serves 50 per request; smaller pages continue from the last trade returned). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
  "chain": "sol",
  "count": 50,
  "next_continuation": "NDg3MDU2ODU1MDAyOTMwMjg=",
  "observed_at_ms": 1798474569985,
  "source_url": "https://gmgn.ai/sol/token/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
  "trades": [
    {
      "amount_usd": 0.05251348224,
      "balance": 0,
      "base_amount": 0.810597,
      "event": "sell",
      "gas_usd": 5.046857142857143e-05,
      "id": "NDg3MDU5MzAwMDAwMDEwNDA=",
      "is_open_or_close": 0,
      "maker": "3SFvQgCYt7t1P9rg51ypwod9UhPwkBRmFkG3ZBXUWZGt",
      "maker_name": null,
      "maker_tags": [
        "sandwich_bot"
      ],
      "maker_token_tags": [],
      "maker_twitter_username": null,
      "price_usd": 0.06478371156073856,
      "quote_address": "So11111111111111111111111111111111111111112",
      "quote_amount": 0.000891873,
      "quote_symbol": null,
      "realized_profit": 5.853279110863501,
      "timestamp": 1798474552,
      "total_trade": 36592,
      "tx_hash": "25M2RmmWfLKhqY95SwUK4Zt8yREXKFMQWfT5JXJZpV8qFib1tvYcd1hFXNdyddqb2sAZ6UYnePumJkm65NnNw4Lv",
      "unrealized_profit": 0
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_continuation` | Opaque pagination cursor to provide in subsequent requests to retrieve older trades. |
| `trades[].event` | Trade action indicating whether the transaction was a buy or sell. |
| `trades[].amount_usd` | Total value of the trade in US dollars. |
| `trades[].price_usd` | Execution price per unit of the base token in US dollars. |
| `trades[].base_amount` | Quantity of the target token bought or sold. |
| `trades[].maker` | Public key or contract address of the wallet that executed the trade. |
| `trades[].maker_tags[]` | Labels classifying maker wallet behavior, such as sandwich_bot or fomo. |
| `trades[].realized_profit` | Cumulative realized profit or loss in USD attributed to the maker's closed position. |
| `trades[].timestamp` | Unix timestamp indicating when the trade occurred, in seconds. |
| `trades[].tx_hash` | On-chain transaction hash for the trade. |

### Notes

- Pass `address_param` as a base58 address for Solana or Tron, or a 0x-prefixed hex string for EVM chains.
- The `chain` parameter defaults to `sol` when omitted.
- Pagination uses cursor tokens; supply `next_continuation` from the response into the `continuation` parameter of the next request.
- To analyze aggregated buyer and seller metrics over time, use [gmgn/token-traders](token-traders.md) or [gmgn/top-buyers](top-buyers.md).
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/token-trades.json`](../../../catalog/models/gmgn/token-trades.json) · Store page: https://www.sandbase.ai/model/gmgn/token-trades
