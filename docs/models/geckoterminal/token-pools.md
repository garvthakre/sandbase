# GeckoTerminal Token Pools API: pricing, parameters and code examples

`geckoterminal/token-pools` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Ftoken-pools#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find every venue for a token and pick the most liquid pool for `pool_ohlcv` / `pool_trades`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Ftoken-pools#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Ftoken-pools#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/token-pools", "address_param": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk", "network": "solana"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/token-pools', {'address_param': 'Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk', 'network': 'solana'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/token-pools", {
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
	result, err := c.Run(ctx, "geckoterminal/token-pools", sandbase.Params{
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

Same call via the path form: `POST /v1/api/geckoterminal/token-pools` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page 1-10 (the public API refuses page > 10).  |
| `sort` | string |  | Sort order.  |
| `network` | string | yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$.  |
| `max_results` | number |  | Keep at most this many of the 20 rows the API serves per page (client-side trim; `served_count` and `next_page` still reflect the full page).  |
| `address_param` | string | yes | Token address (bare or `{network}_{address}`). Pattern: ^[A-Za-z0-9_.:-]+$.  |

## Details

Returns a paginated list of liquidity pools trading a specific token on a designated blockchain network. Requires the network identifier and the token contract address, returning pool addresses, price data, liquidity reserves, and trade volumes for each market venue.

### Use cases

- Identify the most liquid pool for a token to use as a pricing reference.
- Retrieve target pool addresses to supply into OHLCV or trade stream endpoints.
- Compare token pricing discrepancies across different decentralized exchanges on the same network.
- Measure total 24-hour trading volume and liquidity distribution across all venues trading a token.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/token-pools" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk", "network": "solana"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Token address (bare or `{network}_{address}`). Pattern: ^[A-Za-z0-9_.:-]+$. |
| `max_results` | number | No | Keep at most this many of the 20 rows the API serves per page (client-side trim; `served_count` and `next_page` still reflect the full page). |
| `network` | string | Yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$. |
| `page` | number | No | Page 1-10 (the public API refuses page > 10). |
| `sort` | string | No | Sort order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
  "count": 20,
  "network": "solana",
  "next_page": 2,
  "observed_at_ms": 1798477758080,
  "page": 1,
  "pools": [
    {
      "address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
      "base_token": null,
      "base_token_address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
      "base_token_price_native_currency": "0.00192031662218512",
      "base_token_price_quote_token": "0.001920316622",
      "base_token_price_usd": "0.1137177112",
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
        "m15": "-0.011",
        "m30": "1.284",
        "m5": "0.3"
      },
      "quote_token": null,
      "quote_token_address": "So11111111111111111111111111111111111111112",
      "quote_token_price_base_token": "520.74745823",
      "quote_token_price_native_currency": "1.0",
      "quote_token_price_usd": "59.167255058133983845285900566854251390447984105",
      "reserve_in_usd": "2718418.1271",
      "token_price_usd": "0.1137177112",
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
  "served_count": 20,
  "sort": "h24_volume_usd_liquidity_desc",
  "source_url": "https://api.geckoterminal.com/api/v2/networks/solana/tokens/Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk/pools?page=1&sort=h24_volume_usd_liquidity_desc"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pools[].address` | Contract address of the liquidity pool. |
| `pools[].dex` | Identifier of the decentralized exchange running the pool, such as raydium or orca. |
| `pools[].name` | Display pair name representing base and quote tokens. |
| `pools[].token_price_usd` | Current price of the queried token within this specific pool, formatted as a USD string. |
| `pools[].reserve_in_usd` | Total value of token reserves locked in the pool, denominated in USD. |
| `pools[].volume_usd.h24` | Trading volume executed in the pool over the past 24 hours, formatted as a USD string. |
| `pools[].transactions.h24.buys` | Total count of buy transactions recorded in the pool over the past 24 hours. |
| `next_page` | Next page number to request, or null when no further pages exist. |

### Notes

- Pagination is limited to pages 1 through 10 with up to 20 pools per page; requesting a page number above 10 results in an error.
- The address parameter accepts either a bare token address or a prefixed string in the format {network}_{address}.
- Use the returned pool address to fetch granular candlestick or trade data via [geckoterminal/pool-ohlcv](pool-ohlcv.md) and [geckoterminal/pool-trades](pool-trades.md).
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/token-pools.json`](../../../catalog/models/geckoterminal/token-pools.json) · Store page: https://www.sandbase.ai/model/geckoterminal/token-pools
