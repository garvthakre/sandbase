# GMGN Token and Wallet Search API: pricing, parameters and code examples

`gmgn/search` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a token's address from its name or ticker before calling token_detail, token_trades or token_holders; or find tracked wallets by Twitter handle.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/search", "query": "samo"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/search', {'query': 'samo'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/search", {
  "query": "samo"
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
	result, err := c.Run(ctx, "gmgn/search", sandbase.Params{
		"query": "samo",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `limit` | number |  | Maximum tokens (and wallets) to return; the site returns up to about 60 of each.  |
| `query` | string | yes | Name, symbol or address fragment.  |
| `include_wallets` | boolean |  | Also return wallet matches.  |

## Details

This endpoint searches for tokens and wallets across supported blockchains using a text query such as a name, ticker symbol, or address snippet. It takes a search string along with optional parameters for chain selection, item limits, and wallet inclusion. It returns lists of matching tokens with pricing and liquidity metrics, alongside matching wallets with 7-day trading statistics.

### Use cases

- Resolve a token name or ticker symbol to its contract address before calling token detail or trade endpoints.
- Look up trader wallet addresses matching a specific Twitter handle or partial address.
- Perform quick safety checks on search results using honeypot status and holder counts.
- Find active wallets associated with a keyword and evaluate their 7-day realized profit and win rate.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "samo"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `include_wallets` | boolean | No | Also return wallet matches. |
| `limit` | number | No | Maximum tokens (and wallets) to return; the site returns up to about 60 of each. |
| `query` | string | Yes | Name, symbol or address fragment. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chain": "sol",
  "observed_at_ms": 1798474558206,
  "query": "samo",
  "token_count": 20,
  "tokens": [
    {
      "address": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
      "ath_market_cap": 30704248.4072,
      "chain": "sol",
      "created_at": 1618951432,
      "creator": null,
      "exchange": "ray_v2",
      "holder_count": 33452,
      "hot_level": 0,
      "is_honeypot": false,
      "kol_count": 7,
      "launchpad": null,
      "launchpad_platform": "pool_ray",
      "liquidity": 35975.769668,
      "logo": "https://gmgn.ai/external-res/b44c5a2dda718ad61ce1bc000228bb9a_v2.webp",
      "market_cap": 1235534.9099750984,
      "name": "Samoyed Coin",
      "price": 0.00021539209,
      "renounced_freeze_account": true,
      "source_url": "https://gmgn.ai/sol/token/7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
      "swaps_1h": 8,
      "swaps_24h": 0,
      "symbol": "SAMO",
      "telegram": "https://t.me/samoyedcoin",
      "twitter_username": "https://x.com/samoyedcoin",
      "volume_1h": 17,
      "volume_24h": 0,
      "website": "https://samoyedcoin.com/"
    }
  ],
  "wallet_count": 9,
  "wallets": [
    {
      "address": "AJEMVdrw4p8uPgVPEbDq8rsYXcnao43U8STRa4nNqrDP",
      "balance": 0.976035565,
      "chain": "sol",
      "ens": null,
      "follow_count": 0,
      "fund_from": "Binance",
      "fund_from_ts": 1739983713,
      "last_active_time": 1779813050,
      "pnl_7d": -0.0459983070155115,
      "realized_profit_7d": -2.08999000914,
      "remark_count": 1,
      "source_url": "https://gmgn.ai/sol/address/AJEMVdrw4p8uPgVPEbDq8rsYXcnao43U8STRa4nNqrDP",
      "tags": [
        "gmgn"
      ],
      "twitter_name": "SM 🐶",
      "twitter_username": "samoyed_cutedog",
      "win_rate_7d": 0
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tokens[].address` | On-chain mint or contract address for the matched token. |
| `tokens[].price` | Current token price in USD, or null if trading data is unavailable. |
| `tokens[].market_cap` | Estimated token market capitalization in USD. |
| `tokens[].liquidity` | Total pool liquidity for the token in USD. |
| `tokens[].holder_count` | Total number of unique wallet addresses currently holding the token. |
| `tokens[].is_honeypot` | Boolean flag indicating whether the token contract code prevents selling. |
| `wallets[].address` | Public blockchain address of the matched wallet. |
| `wallets[].pnl_7d` | Profit and loss ratio over the trailing 7 days expressed as a decimal. |
| `wallets[].realized_profit_7d` | Total realized profit or loss generated by the wallet over the trailing 7 days in USD. |

### Notes

- The chain parameter defaults to sol; other supported chain slugs are eth, base, bsc, tron, and monad.
- Set include_wallets to true to receive wallet matches, as only token matches are returned by default.
- The limit parameter caps the maximum count for tokens and wallets up to approximately 60 items each.
- Use the retrieved token address to fetch deeper market data via [gmgn/token-detail](token-detail.md) or holder breakdowns via [gmgn/token-holders](token-holders.md).
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/search.json`](../../../catalog/models/gmgn/search.json) · Store page: https://www.sandbase.ai/model/gmgn/search
