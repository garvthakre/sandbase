# GeckoTerminal Pool Trades API: pricing, parameters and code examples

`geckoterminal/pool-trades` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Fpool-trades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent order flow of a pool: whales (`min_volume_usd`), buy/sell pressure, last-trade prices.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Fpool-trades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Fpool-trades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/pool-trades", "network": "solana", "pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/pool-trades', {'network': 'solana', 'pool_address': 'Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/pool-trades", {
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
	result, err := c.Run(ctx, "geckoterminal/pool-trades", sandbase.Params{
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

Same call via the path form: `POST /v1/api/geckoterminal/pool-trades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return of the up-to-300 served.  |
| `network` | string | yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$.  |
| `pool_address` | string | yes | Pool address (bare or `{network}_{address}`). Pattern: ^[A-Za-z0-9_.:-]+$.  |
| `min_volume_usd` | number |  | Only trades with volume_in_usd greater than this.  |

## Details

Returns up to 300 of the most recent trades for a specific decentralized exchange liquidity pool within the past 24 hours, ordered newest first. Requires a network identifier and a pool address. Each trade record includes transaction hashes, swap directions, token amounts, execution prices, and USD volumes.

### Use cases

- Track real-time buy and sell pressure for a specific pool.
- Filter for high-value whale transactions by setting a minimum USD volume floor.
- Inspect the most recent executed prices and swap sizes on a decentralized exchange.
- Monitor specific trader wallet addresses interacting with a given liquidity pool.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/pool-trades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"network": "solana", "pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Rows to return of the up-to-300 served. |
| `min_volume_usd` | number | No | Only trades with volume_in_usd greater than this. |
| `network` | string | Yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$. |
| `pool_address` | string | Yes | Pool address (bare or `{network}_{address}`). Pattern: ^[A-Za-z0-9_.:-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 300,
  "min_volume_usd": 0,
  "network": "solana",
  "observed_at_ms": 1798477751869,
  "pool_address": "Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp",
  "served_count": 300,
  "source_url": "https://api.geckoterminal.com/api/v2/networks/solana/pools/Q2sPHPdUWFMg7M7wwrQKLrn619cAucfRsmhVJffodSp/trades?trade_volume_in_usd_greater_than=0",
  "trades": [
    {
      "block_number": 487072619,
      "block_timestamp": "2026-12-28T17:03:52Z",
      "from_token_address": "So11111111111111111111111111111111111111112",
      "from_token_amount": "5.07100833",
      "id": "solana_487072619_37EUW6X1a6cigSzMqvWUv1dRPiWdEtFhcWrNUPVywyYbbXY4giTZHhPCGpXSkktaxKK6qMd8HrWrZ5bsAgdfxWFL_50_1798477439",
      "kind": "buy",
      "price_from_in_currency_token": "1.0",
      "price_from_in_usd": "59.198234976533582598226973510933029643343939519",
      "price_to_in_currency_token": "0.00192096455585064",
      "price_to_in_usd": "0.113717711158838596340562372127199449443994560892847194413502641",
      "to_token_address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
      "to_token_amount": "2639.823996",
      "tx_from_address": "5g1mPDQMYUc7ic4DwaSGHkvgdykbFZsjiswR8eKfdn8E",
      "tx_hash": "37EUW6X1a6cigSzMqvWUv1dRPiWdEtFhcWrNUPVywyYbbXY4giTZHhPCGpXSkktaxKK6qMd8HrWrZ5bsAgdfxWFL",
      "volume_in_usd": "300.19474268729915188035202590463073939353404635586519327"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of trades returned in the response array. |
| `trades[].block_number` | Block height where the swap transaction was included on-chain. |
| `trades[].block_timestamp` | UTC timestamp of the block in ISO 8601 format. |
| `trades[].kind` | Direction of the trade relative to the base token, labeled as 'buy' or 'sell'. |
| `trades[].tx_hash` | Unique transaction hash identifying the trade on the blockchain. |
| `trades[].tx_from_address` | Wallet address that initiated the swap transaction. |
| `trades[].from_token_amount` | Quantity of the input token sold in the trade, formatted as a decimal string. |
| `trades[].to_token_amount` | Quantity of the output token received in the trade, formatted as a decimal string. |
| `trades[].volume_in_usd` | Total trade value in US dollars at the time of execution, formatted as a high-precision decimal string. |
| `trades[].price_to_in_usd` | Effective price per unit of the received token expressed in USD. |

### Notes

- The API returns a single unpaginated page with a maximum of 300 trades from the past 24 hours.
- Use `min_volume_usd` to exclude smaller swaps and isolate transactions above a specific dollar threshold.
- The `limit` parameter truncates the number of returned records client-side from the maximum 300 served rows.
- To find network identifiers or pool addresses, query [geckoterminal/list-networks](list-networks.md) or [geckoterminal/search-pools](search-pools.md).
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/pool-trades.json`](../../../catalog/models/geckoterminal/pool-trades.json) · Store page: https://www.sandbase.ai/model/geckoterminal/pool-trades
