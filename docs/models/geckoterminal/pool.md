# GeckoTerminal Pool API: pricing, parameters and code examples

`geckoterminal/pool` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Fpool#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Detail for a pool address from `search_pools`, `token`, `token_pools` or `list_pools`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Fpool#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Fpool#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/pool", "network": "solana", "pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/pool', {'network': 'solana', 'pool_address': 'Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/pool", {
  "network": "solana",
  "pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp"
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
	result, err := c.Run(ctx, "geckoterminal/pool", sandbase.Params{
		"network": "solana",
		"pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geckoterminal/pool` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `network` | string | yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$.  |
| `pool_address` | string | yes | Pool address, bare or in the `{network}_{address}` id form the list functions return. Pattern: ^[A-Za-z0-9_.:-]+$.  |

## Details

This endpoint returns detailed market data for a single liquidity pool, including its base token, quote token, and decentralized exchange (DEX). It requires a network identifier and a pool contract address.

### Use cases

- Inspect current token prices, market capitalization, and fully diluted valuation for a specific trading pair.
- Evaluate pool liquidity reserves and the percentage of locked liquidity.
- Monitor short- and medium-term price changes and USD trading volume across standard time intervals.
- Track transaction counts and unique buyer-versus-seller activity over rolling windows from 5 minutes to 24 hours.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/pool" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"network": "solana", "pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `network` | string | Yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$. |
| `pool_address` | string | Yes | Pool address, bare or in the `{network}_{address}` id form the list functions return. Pattern: ^[A-Za-z0-9_.:-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
  "base_token": {
    "address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
    "coingecko_coin_id": "useless-3",
    "decimals": 6,
    "id": "solana_Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
    "image_url": "https://coin-images.coingecko.com/coins/images/55684/large/coingeckoupdate.png?1755203747",
    "name": "USELESS COIN",
    "network": "solana",
    "symbol": "USELESS",
    "url": "https://www.geckoterminal.com/solana/tokens/Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk"
  },
  "base_token_address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
  "base_token_price_native_currency": "0.00192031662218512",
  "base_token_price_quote_token": "0.001920316622",
  "base_token_price_usd": "0.113717711158838596340562372127199449443994560892847194413502641",
  "dex": "raydium",
  "dex_name": "Raydium",
  "fdv_usd": "113612703.105637",
  "id": "solana_Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
  "locked_liquidity_percentage": "98.4299999999972",
  "market_cap_usd": "113710929.305414",
  "name": "USELESS / SOL",
  "network": "solana",
  "observed_at_ms": 1798477747003,
  "pool_created_at": "2026-05-01T00:03:14Z",
  "pool_fee_percentage": null,
  "price_change_percentage": {
    "h1": "0.684",
    "h24": "-6.361",
    "h6": "6.225",
    "m15": "-0.011",
    "m30": "1.284",
    "m5": "0.298"
  },
  "quote_token": {
    "address": "So11111111111111111111111111111111111111112",
    "coingecko_coin_id": "wrapped-solana",
    "decimals": 9,
    "id": "solana_So11111111111111111111111111111111111111112",
    "image_url": "https://coin-images.coingecko.com/coins/images/21629/large/solana.jpg?1696520989",
    "name": "Wrapped SOL",
    "network": "solana",
    "symbol": "SOL",
    "url": "https://www.geckoterminal.com/solana/tokens/So11111111111111111111111111111111111111112"
  },
  "quote_token_address": "So11111111111111111111111111111111111111112",
  "quote_token_price_base_token": "520.74745823",
  "quote_token_price_native_currency": "1.0",
  "quote_token_price_usd": "59.198234976533582598226973510933029643343939519",
  "reserve_in_usd": "2718418.1271",
  "source_url": "https://api.geckoterminal.com/api/v2/networks/solana/pools/Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp?include=base_token%2Cquote_token%2Cdex",
  "token_price_usd": null,
  "transactions": {
    "h1": {
      "buyers": 34,
      "buys": 77,
      "sellers": 25,
      "sells": 52
    },
    "h24": {
      "buyers": 230,
      "buys": 1365,
      "sellers": 322,
      "sells": 1634
    },
    "h6": {
      "buyers": 78,
      "buys": 500,
      "sellers": 145,
      "sells": 789
    },
    "m15": {
      "buyers": 10,
      "buys": 26,
      "sellers": 7,
      "sells": 9
    },
    "m30": {
      "buyers": 12,
      "buys": 41,
      "sellers": 9,
      "sells": 11
    },
    "m5": {
      "buyers": 4,
      "buys": 11,
      "sellers": 1,
      "sells": 1
    }
  },
  "url": "https://www.geckoterminal.com/solana/pools/Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
  "volume_usd": {
    "h1": "54877.1175593261",
    "h24": "778708.532286614",
    "h6": "370191.97315023",
    "m15": "13400.6249802908",
    "m30": "18839.2759181629",
    "m5": "2155.8150989512"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `base_token.symbol` | Ticker symbol of the base token in the pool pair. |
| `base_token_price_usd` | Current price of the base token expressed in USD as a decimal string. |
| `quote_token_price_base_token` | Price of the quote token expressed in units of the base token. |
| `reserve_in_usd` | Total value of pooled assets locked as reserves, formatted in USD as a decimal string. |
| `locked_liquidity_percentage` | Proportion of total pool liquidity that is locked, expressed as a percentage string. |
| `price_change_percentage.h24` | Relative price change over the past 24 hours, formatted as a percentage string. |
| `volume_usd.h24` | Total trading volume in USD recorded over the last 24 hours. |
| `transactions.h1.buys` | Count of buy orders executed in the pool over the past hour. |
| `pool_created_at` | Creation timestamp of the liquidity pool in ISO 8601 UTC format. |

### Notes

- The `pool_address` parameter accepts either the raw contract address or the prefixed `{network}_{address}` format returned by endpoints like [geckoterminal/search-pools](search-pools.md).
- Valid network identifiers (such as `solana` or `eth`) can be retrieved using [geckoterminal/list-networks](list-networks.md).
- Passing an invalid or unregistered network or pool address returns a `not_found` error.
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/pool.json`](../../../catalog/models/geckoterminal/pool.json) · Store page: https://www.sandbase.ai/model/geckoterminal/pool
