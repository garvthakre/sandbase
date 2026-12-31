# GeckoTerminal Top and Trending Pools API: pricing, parameters and code examples

`geckoterminal/list-pools` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Flist-pools#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Market overview: what is hot, what is new, what is biggest on a chain or dex.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Flist-pools#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Flist-pools#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/list-pools", "kind": "top"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/list-pools', {'kind': 'top'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/list-pools", {
  "kind": "top"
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
	result, err := c.Run(ctx, "geckoterminal/list-pools", sandbase.Params{
		"kind": "top",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geckoterminal/list-pools` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dex` | string |  | Dex id (kind=top only), e.g. `raydium`. Pattern: ^[A-Za-z0-9_-]+$.  |
| `kind` | string | yes | Listing kind.  |
| `page` | number |  | Page 1-10 (the public API refuses page > 10).  |
| `sort` | string |  | kind=top only.  |
| `network` | string |  | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$.  |
| `duration` | string |  | kind=trending only; default 24h.  |
| `max_results` | number |  | Keep at most this many of the 20 rows the API serves per page (client-side trim; `served_count` and `next_page` still reflect the full page).  |

## Details

This endpoint returns paginated listings of decentralized liquidity pools categorized as top, trending, or newly created. It provides pricing, reserve liquidity, FDV, volume metrics, and transaction counts across multiple time windows. Requests require a listing category (`kind`) and accept optional filters for network, DEX, duration, and page number.

### Use cases

- Identify the largest liquidity pools on a specific network ranked by 24-hour trading volume or transaction count.
- Monitor newly created pools globally or on a specific chain as soon as they go live.
- Scan for trending pools over short windows like 5 minutes or 1 hour to detect sudden momentum shifts.
- Collect pool addresses and network identifiers to fetch detailed OHLCV candles or trade histories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/list-pools" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kind": "top", "network": "solana"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dex` | string | No | Dex id (kind=top only), e.g. `raydium`. Pattern: ^[A-Za-z0-9_-]+$. |
| `duration` | string | No | kind=trending only; default 24h. |
| `kind` | string | Yes | Listing kind. |
| `max_results` | number | No | Keep at most this many of the 20 rows the API serves per page (client-side trim; `served_count` and `next_page` still reflect the full page). |
| `network` | string | No | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$. |
| `page` | number | No | Page 1-10 (the public API refuses page > 10). |
| `sort` | string | No | kind=top only. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "dex": null,
  "duration": null,
  "kind": "top",
  "network": "solana",
  "next_page": 2,
  "observed_at_ms": 1798477744268,
  "page": 1,
  "pools": [
    {
      "address": "EuwxKRgoWpyWaghogQWV7DYsDVCDWJKgiq1okGqKVZpB",
      "base_token": null,
      "base_token_address": "SdHHyepunt1cwoK2XcdLBEYJXLPz46k3RRXtorbpump",
      "base_token_price_native_currency": "0.0407205239592346",
      "base_token_price_quote_token": "0.04072052396",
      "base_token_price_usd": "2.40223401462872450378200166804460830565132999675977159800114712",
      "dex": "pumpswap",
      "fdv_usd": "2402231977.64373",
      "id": "solana_EuwxKRgoWpyWaghogQWV7DYsDVCDWJKgiq1okGqKVZpB",
      "locked_liquidity_percentage": null,
      "market_cap_usd": null,
      "name": "USFF / SOL",
      "network": "solana",
      "pool_created_at": "2026-12-27T17:20:19Z",
      "pool_fee_percentage": null,
      "price_change_percentage": {
        "h1": "0",
        "h24": "6.836",
        "h6": "1.412",
        "m15": "0",
        "m30": "0",
        "m5": "0"
      },
      "quote_token": null,
      "quote_token_address": "So11111111111111111111111111111111111111112",
      "quote_token_price_base_token": "24.557640786",
      "quote_token_price_native_currency": "1.0",
      "quote_token_price_usd": "58.826860241722995243621446954582872587813221246",
      "reserve_in_usd": "0.0236",
      "token_price_usd": null,
      "transactions": {
        "h1": {
          "buyers": 0,
          "buys": 0,
          "sellers": 0,
          "sells": 0
        },
        "h24": {
          "buyers": 1935,
          "buys": 118494,
          "sellers": 1913,
          "sells": 154226
        },
        "h6": {
          "buyers": 1852,
          "buys": 15108,
          "sellers": 1826,
          "sells": 14880
        },
        "m15": {
          "buyers": 0,
          "buys": 0,
          "sellers": 0,
          "sells": 0
        },
        "m30": {
          "buyers": 0,
          "buys": 0,
          "sellers": 0,
          "sells": 0
        },
        "m5": {
          "buyers": 0,
          "buys": 0,
          "sellers": 0,
          "sells": 0
        }
      },
      "url": "https://www.geckoterminal.com/solana/pools/EuwxKRgoWpyWaghogQWV7DYsDVCDWJKgiq1okGqKVZpB",
      "volume_usd": {
        "h1": "0.0",
        "h24": "34090245.4892362",
        "h6": "3249804.08586786",
        "m15": "0.0",
        "m30": "0.0",
        "m5": "0.0"
      }
    }
  ],
  "served_count": 20,
  "sort": null,
  "source_url": "https://api.geckoterminal.com/api/v2/networks/solana/pools?page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pools[].address` | The on-chain contract address of the liquidity pool. |
| `pools[].base_token_price_usd` | The current price of the base token in US dollars, returned as a high-precision decimal string. |
| `pools[].fdv_usd` | The fully diluted valuation of the token pool in US dollars. |
| `pools[].price_change_percentage.h24` | The percentage price change of the pool over the past 24 hours. |
| `pools[].reserve_in_usd` | The total value of pooled liquidity reserves expressed in US dollars. |
| `pools[].transactions.h24.buys` | The total number of buy transactions executed in the pool over the past 24 hours. |
| `pools[].volume_usd.h24` | Total trading volume in the pool over the past 24 hours in US dollars. |
| `next_page` | The sequential page index for the next request, or null if no further pages exist. |

### Notes

- Pagination is limited to pages 1 through 10, returning up to 20 pools per page.
- The `dex` and `sort` parameters are only evaluated when `kind` is `top`, while `duration` applies only to `trending` queries.
- Valid network identifiers can be discovered using [geckoterminal/list-networks](list-networks.md).
- Individual pool addresses from the response can be queried directly using [geckoterminal/pool](pool.md) or [geckoterminal/pool-ohlcv](pool-ohlcv.md).
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/list-pools.json`](../../../catalog/models/geckoterminal/list-pools.json) · Store page: https://www.sandbase.ai/model/geckoterminal/list-pools
