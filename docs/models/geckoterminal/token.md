# GeckoTerminal Token API: pricing, parameters and code examples

`geckoterminal/token` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Ftoken#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Token-level market data and the pools to chart or trade it; the first top pool is usually the one to pass to `pool_ohlcv`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Ftoken#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Ftoken#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/token", "address_param": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk", "network": "solana"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/token', {'address_param': 'Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk', 'network': 'solana'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/token", {
  "address_param": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
  "network": "solana"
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
	result, err := c.Run(ctx, "geckoterminal/token", sandbase.Params{
		"address_param": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
		"network": "solana",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geckoterminal/token` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `network` | string | yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$.  |
| `address_param` | string | yes | Token address (bare or `{network}_{address}`). Pattern: ^[A-Za-z0-9_.:-]+$.  |

## Details

Returns market valuation metrics, supply figures, and top liquidity pools for a specified token on a supported blockchain. It requires the network identifier and the token contract address.

### Use cases

- Displaying a token's spot price, market capitalization, and 24-hour volume on an asset dashboard.
- Identifying the most liquid pool address to fetch candlestick charts from geckoterminal/pool-ohlcv.
- Comparing liquidity reserves and transaction counts across different DEX pools trading the token.
- Evaluating fully diluted valuation against total supply and current liquidity depth.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/token" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk", "network": "solana"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Token address (bare or `{network}_{address}`). Pattern: ^[A-Za-z0-9_.:-]+$. |
| `network` | string | Yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
  "coingecko_coin_id": "useless-3",
  "decimals": 6,
  "fdv_usd": "113612703.064513",
  "id": "solana_Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
  "image_url": "https://coin-images.coingecko.com/coins/images/55684/large/coingeckoupdate.png?1755203747",
  "market_cap_usd": "113710929.264255",
  "name": "USELESS COIN",
  "network": "solana",
  "normalized_total_supply": "999076589.800698",
  "observed_at_ms": 1798477751875,
  "price_usd": "0.1137177112",
  "source_url": "https://api.geckoterminal.com/api/v2/networks/solana/tokens/Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk?include=top_pools",
  "symbol": "USELESS",
  "top_pools": [
    {
      "address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
      "base_token": null,
      "base_token_address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
      "base_token_price_native_currency": "0.00192031662218512",
      "base_token_price_quote_token": "0.001920316622",
      "base_token_price_usd": "0.113717711158838596340562372127199449443994560892847194413502641",
      "dex": "raydium",
      "fdv_usd": "113612703.105637",
      "id": "solana_Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
      "locked_liquidity_percentage": null,
      "market_cap_usd": "113710929.305414",
      "name": "USELESS / SOL",
      "network": "solana",
      "pool_created_at": "2026-05-01T00:03:14Z",
      "pool_fee_percentage": null,
      "price_change_percentage": {
        "h1": "0.68",
        "h24": "-6.36",
        "h6": "6.23",
        "m15": "-0.01",
        "m30": "1.28",
        "m5": "0.3"
      },
      "quote_token": null,
      "quote_token_address": "So11111111111111111111111111111111111111112",
      "quote_token_price_base_token": "520.74745823",
      "quote_token_price_native_currency": "1.0",
      "quote_token_price_usd": "59.198234976533582598226973510933029643343939519",
      "reserve_in_usd": "2718418.1271",
      "token_price_usd": "0.113717711158838596340562372127199449443994560892847194413502641",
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
  ],
  "total_reserve_in_usd": "2396584.440709474507039688647142540926400795624215488482312630825474870424706",
  "total_supply": "999076589800698.0",
  "url": "https://www.geckoterminal.com/solana/tokens/Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
  "volume_usd_h24": "1447278.05017393"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price_usd` | Current token spot price expressed in USD as a decimal string. |
| `market_cap_usd` | Estimated market capitalization of the token in USD. |
| `fdv_usd` | Fully diluted valuation of the token in USD based on total supply and current price. |
| `normalized_total_supply` | Total supply of the token formatted as a decimal string adjusted for decimals. |
| `total_reserve_in_usd` | Total liquidity reserves across all indexed pools for this token in USD. |
| `volume_usd_h24` | Total trading volume for the token over the last 24 hours in USD. |
| `top_pools[].address` | Contract address of a decentralized exchange liquidity pool trading the token. |
| `top_pools[].dex` | Identifier of the decentralized exchange where the pool is deployed, such as raydium or orca. |
| `top_pools[].price_change_percentage.h24` | Price change percentage for the pool over the past 24 hours. |
| `top_pools[].volume_usd.h24` | Trading volume in USD for this specific pool over the past 24 hours. |

### Notes

- The address parameter accepts either a bare token contract address or a combined format like `{network}_{address}`.
- If the provided address does not exist on the specified network, the API responds with a `not_found` error.
- The first entry in `top_pools` typically represents the primary liquidity pool and can be supplied to [geckoterminal/pool-ohlcv](pool-ohlcv.md).
- Network identifiers can be retrieved via [geckoterminal/list-networks](list-networks.md).
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/token.json`](../../../catalog/models/geckoterminal/token.json) · Store page: https://www.sandbase.ai/model/geckoterminal/token
