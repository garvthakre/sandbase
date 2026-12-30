# GMGN Token Detail API: pricing, parameters and code examples

`gmgn/token-detail` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Ftoken-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details for a token address from search, trending_tokens or new_pairs, or a pasted gmgn.ai token page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftoken-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftoken-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/token-detail", "address_param": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU", "chain": "sol"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/token-detail', {'address_param': '7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU', 'chain': 'sol'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/token-detail", {
  "address_param": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
  "chain": "sol"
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
	result, err := c.Run(ctx, "gmgn/token-detail", sandbase.Params{
		"address_param": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
		"chain": "sol",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/token-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternative to chain+address: a gmgn.ai token page URL such as https://gmgn.ai/sol/token/<address>. Pattern: ^https?://(www\.)?gmgn\.ai/.  |
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `addresses` | array |  | Batch alternative to `address`.  |
| `address_param` | string |  | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}\|[1-9A-HJ-NP-Za-km-z]{32,44})$.  |

## Details

Returns profile details for one or more tokens on a supported blockchain, including supply, liquidity, security flags, all-time high records, and trader wallet classifications. Requests accept a single contract address, an array of up to 20 addresses with a chain slug, or a direct gmgn.ai token URL.

### Use cases

- Verify contract security flags, tax percentages, and mint authority renouncement before buying a token.
- Populate a token dashboard with current holder counts, total supply, all-time high metrics, and active liquidity pool addresses.
- Evaluate trading dynamics by inspecting counts of snipers, bundlers, smart money wallets, and fresh wallets.
- Fetch social media links, project logos, and launchpad statuses for tokens discovered via other discovery endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/token-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU", "chain": "sol"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | No | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}/[1-9A-HJ-NP-Za-km-z]{32,44})$. |
| `addresses` | array<string> | No | Batch alternative to `address`. |
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `url` | string | No | Alternative to chain+address: a gmgn.ai token page URL such as https://gmgn.ai/sol/token/<address>. Pattern: ^https?://(www\.)?gmgn\.ai/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chain": "sol",
  "count": 1,
  "observed_at_ms": 1798477661717,
  "tokens": [
    {
      "address": "7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
      "ath_market_cap": 30704248.4072,
      "ath_price": 0.0053524748999839,
      "ath_timestamp": 1747008000,
      "banner": null,
      "biggest_pool_address": "EyDgEU9BdG7m6ZK4bYERxbN4NCJ129WzPtv23dBkfsLg",
      "bot_degen_rate": 0.0013,
      "chain": "sol",
      "creation_timestamp": 1618951432,
      "creator_address": null,
      "creator_hold_rate": 0,
      "creator_stat": null,
      "creator_token_status": "creator_close",
      "decimals": 9,
      "dev_team_hold_rate": 0,
      "fresh_wallet_rate": 0.0021,
      "holder_count": 33452,
      "launch_quote_address": null,
      "launchpad": null,
      "launchpad_platform": "pool_ray",
      "launchpad_progress": 1,
      "launchpad_status": 1,
      "links": {
        "description": null,
        "discord": null,
        "geckoterminal": "https://www.geckoterminal.com/solana/tokens/7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
        "gmgn": "https://gmgn.ai/sol/token/7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
        "telegram": "https://t.me/samoyedcoin",
        "twitter_username": "samoyedcoin",
        "website": "https://samoyedcoin.com/"
      },
      "liquidity": 35522.63654525791,
      "logo": "https://gmgn.ai/external-res/b44c5a2dda718ad61ce1bc000228bb9a_v2.webp",
      "migrated_pool_exchange": null,
      "migrated_timestamp": 0,
      "name": "Samoyed Coin",
      "open_timestamp": null,
      "rug_ratio": 0.176471,
      "security": {
        "burn_ratio": 0,
        "burn_status": "none",
        "buy_tax": 0,
        "flags": [],
        "is_blacklist": null,
        "is_honeypot": null,
        "is_locked": false,
        "is_open_source": null,
        "is_renounced": null,
        "is_show_alert": false,
        "lock_percent": 0,
        "renounced_freeze_account": true,
        "renounced_mint": true,
        "sell_tax": 0,
        "top_10_holder_rate": 0.3154
      },
      "source_url": "https://gmgn.ai/sol/token/7xKXtg2CW87d97TXJSDpbD5jBkheTqA83TZRuJosgAsU",
      "standard": null,
      "symbol": "SAMO",
      "top_10_holder_rate": 0.3154,
      "total_supply": 5736213014.949149,
      "trade_stat": {
        "bundler_wallets": 486,
        "fresh_wallets": 924,
        "rat_trader_wallets": 25,
        "renowned_wallets": 7,
        "smart_wallets": 12,
        "sniper_wallets": 989,
        "top_wallets": 6,
        "updated_at": 1798437904465,
        "whale_wallets": 42
      },
      "visiting_count": null
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tokens[].address` | Token contract or mint address on the queried chain. |
| `tokens[].ath_price` | Recorded all-time high price of the token in USD. |
| `tokens[].holder_count` | Total count of distinct wallet addresses holding the token. |
| `tokens[].liquidity` | Total pool liquidity for the token in USD. |
| `tokens[].security.renounced_mint` | Boolean flag indicating whether the mint authority has been renounced. |
| `tokens[].security.top_10_holder_rate` | Fraction of the total token supply held by the top 10 wallets, represented as a decimal. |
| `tokens[].trade_stat.sniper_wallets` | Count of wallets tagged as snipers that traded this token. |
| `tokens[].links.website` | Official project website URL, or null if not provided. |

### Notes

- Tokens can be specified individually via `address_param`, as a batch of up to 20 using `addresses`, or by providing a full gmgn.ai token page URL in `url`.
- Addresses must match the chain format: base58 for Solana and Tron, or 0x-prefixed hex for EVM chains like Ethereum, Base, and BSC.
- You can pair this endpoint with [gmgn/trending-tokens](trending-tokens.md) or [gmgn/new-pairs](new-pairs.md) to resolve full metadata for newly discovered addresses.
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/token-detail.json`](../../../catalog/models/gmgn/token-detail.json) · Store page: https://www.sandbase.ai/model/gmgn/token-detail
