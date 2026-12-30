# GeckoTerminal Search Pools API: pricing, parameters and code examples

`geckoterminal/search-pools` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Fsearch-pools#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to resolve a ticker like `USELESS` or a token address to pool addresses for `pool`, `pool_ohlcv` and `pool_trades`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Fsearch-pools#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Fsearch-pools#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/search-pools", "query": "USELESS"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/search-pools', {'query': 'USELESS'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/search-pools", {
  "query": "USELESS"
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
	result, err := c.Run(ctx, "geckoterminal/search-pools", sandbase.Params{
		"query": "USELESS",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geckoterminal/search-pools` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page 1-10 (the public API refuses page > 10).  |
| `query` | string | yes | Token symbol, pool name or token/pool address.  |
| `network` | string |  | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$.  |
| `max_results` | number |  | Keep at most this many of the 20 rows the API serves per page (client-side trim; `served_count` and `next_page` still reflect the full page).  |

## Details

This endpoint searches decentralized exchange (DEX) liquidity pools across all supported networks or filtered to a single network. It requires a search query string containing a token symbol, pool name, or token or pool contract address, with optional network filtering and page selection. Results return pool addresses, base and quote asset identifiers, USD valuations, liquidity reserves, and multi-window volume and transaction statistics.

### Use cases

- Resolve a token ticker symbol or contract address to active DEX pool addresses across networks.
- Compare liquidity, 24-hour trading volume, and transaction counts across different DEXes for a target token pair.
- Retrieve base and quote token contract addresses needed to query individual token metadata or prices.
- Obtain pool identifiers and network names to use as inputs for OHLCV charting or trade history endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/search-pools" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "USELESS"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_results` | number | No | Keep at most this many of the 20 rows the API serves per page (client-side trim; `served_count` and `next_page` still reflect the full page). |
| `network` | string | No | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$. |
| `page` | number | No | Page 1-10 (the public API refuses page > 10). |
| `query` | string | Yes | Token symbol, pool name or token/pool address. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "network": null,
  "next_page": 2,
  "observed_at_ms": 1798474845672,
  "page": 1,
  "pools": [
    {
      "address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
      "base_token": null,
      "base_token_address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
      "base_token_price_native_currency": "0.00190543708262514",
      "base_token_price_quote_token": "0.001905437083",
      "base_token_price_usd": "0.11261372074099059394035248151376343082303546945677650249757588",
      "dex": "raydium",
      "fdv_usd": "112548841.794001",
      "id": "solana_Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
      "locked_liquidity_percentage": null,
      "market_cap_usd": "112646148.210595",
      "name": "USELESS / SOL",
      "network": "solana",
      "pool_created_at": "2026-05-01T00:03:14Z",
      "pool_fee_percentage": null,
      "price_change_percentage": {
        "h1": "-1.484",
        "h24": "-8.825",
        "h6": "5.11",
        "m15": "-0.259",
        "m30": "-0.85",
        "m5": "0"
      },
      "quote_token": null,
      "quote_token_address": "So11111111111111111111111111111111111111112",
      "quote_token_price_base_token": "524.813970043",
      "quote_token_price_native_currency": "1.0",
      "quote_token_price_usd": "58.78922227644642188920887632111272575923611652",
      "reserve_in_usd": "2706407.8388",
      "token_price_usd": null,
      "transactions": {
        "h1": {
          "buyers": 23,
          "buys": 66,
          "sellers": 10,
          "sells": 74
        },
        "h24": {
          "buyers": 225,
          "buys": 1314,
          "sellers": 313,
          "sells": 1647
        },
        "h6": {
          "buyers": 63,
          "buys": 455,
          "sellers": 129,
          "sells": 762
        },
        "m15": {
          "buyers": 4,
          "buys": 4,
          "sellers": 5,
          "sells": 14
        },
        "m30": {
          "buyers": 17,
          "buys": 32,
          "sellers": 6,
          "sells": 15
        },
        "m5": {
          "buyers": 0,
          "buys": 0,
          "sellers": 0,
          "sells": 0
        }
      },
      "url": "https://www.geckoterminal.com/solana/pools/Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
      "volume_usd": {
        "h1": "26658.3818273917",
        "h24": "743398.855641449",
        "h6": "325416.381049557",
        "m15": "2549.887276858",
        "m30": "3866.7040686286",
        "m5": "0.0"
      }
    }
  ],
  "query": "USELESS",
  "served_count": 20,
  "source_url": "https://api.geckoterminal.com/api/v2/search/pools?query=USELESS&page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pools[].address` | The on-chain contract address of the liquidity pool. |
| `pools[].network` | The network identifier where the pool is deployed, such as 'solana' or 'eth'. |
| `pools[].dex` | The identifier of the decentralized exchange hosting the pool, such as 'raydium' or 'orca'. |
| `pools[].base_token_address` | The on-chain contract address of the primary or base token in the pair. |
| `pools[].quote_token_address` | The on-chain contract address of the paired quote asset. |
| `pools[].base_token_price_usd` | The price of one base token expressed in USD as a string-formatted floating-point value. |
| `pools[].reserve_in_usd` | Total estimated value of the pool's pooled token reserves in USD. |
| `pools[].volume_usd.h24` | Total trading volume in USD executed in this pool over the trailing 24 hours. |
| `pools[].transactions.h24.buys` | The total number of buy transactions executed in the pool over the trailing 24 hours. |
| `next_page` | The index of the subsequent results page, or null if there are no additional pages. |

### Notes

- Pagination is supported up to a maximum of page 10, with up to 20 pools returned per page.
- Queries that match no pools return an HTTP 200 with an empty `pools` array rather than an error response.
- Pool addresses and network IDs retrieved here can be passed directly to [geckoterminal/pool](pool.md) or [geckoterminal/pool-ohlcv](pool-ohlcv.md).
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/search-pools.json`](../../../catalog/models/geckoterminal/search-pools.json) · Store page: https://www.sandbase.ai/model/geckoterminal/search-pools
