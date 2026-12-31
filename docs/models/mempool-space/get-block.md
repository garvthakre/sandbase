# mempool.space Block Details API: pricing, parameters and code examples

`mempool-space/get-block` · data API · mempool.space · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mempool-space.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mempool-space%2Fget-block#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Looking up a block's time, miner pool, fees or confirmations, or resolving a height to its hash.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fget-block#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fget-block#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mempool-space/get-block", "hash": "00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mempool-space/get-block', {'hash': '00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mempool-space/get-block", {
  "hash": "00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086"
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
	result, err := c.Run(ctx, "mempool-space/get-block", sandbase.Params{
		"hash": "00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mempool-space/get-block` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `hash` | string |  | Block hash (64 hex characters) or a `https://mempool.space/block/<hash or height>` URL. return `hash` or `height`, not both. Pattern: ^(?:[0-9a-fA-F]{64}\|https?://(?:www\.)?mempool\.space/\S*)$.  |
| `height` | number |  | Block height (0 = genesis). return `hash` or `height`, not both.  |

## Details

Returns detailed header, size, consensus, and mining pool metrics for a single Bitcoin mainnet block. Provide either a 64-character block hash (or block URL) or an integer block height. It provides block metadata and reward summaries, but does not list individual transactions.

### Use cases

- Verify whether a specific block is part of the best chain and how many confirmations it has.
- Resolve a numeric block height into its matching 64-character block hash.
- Inspect block fee economics, including average fee rates, fee ranges, and total fees collected.
- Identify the mining pool that mined a block alongside the block's difficulty, size, and weight.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mempool-space/get-block" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"hash": "00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `hash` | string | No | Block hash (64 hex characters) or a `https://mempool.space/block/<hash or height>` URL. return `hash` or `height`, not both. Pattern: ^(?:[0-9a-fA-F]{64}/https?://(?:www\.)?mempool\.space/\S*)$. |
| `height` | number | No | Block height (0 = genesis). return `hash` or `height`, not both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://mempool.space/api/v1/block/00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086",
  "avg_fee_rate": 2,
  "bits": 386021594,
  "confirmations": 8,
  "difficulty": 126670117964737.3,
  "fee_range": [
    1
  ],
  "hash": "00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086",
  "height": 982028,
  "in_best_chain": true,
  "median_fee_rate": 2.05,
  "median_time": 1798472054,
  "merkle_root": "56cdb77011d8d9c31a9192dafebf84182485d957106696022ff2d75f8f347cfc",
  "next_block_hash": "00000000000000000000ad9bea0f3b9f7c20afc0abae8eb1f3100f69ec5ea786",
  "nonce": 135515906,
  "observed_at_ms": 1798477795062,
  "pool_name": "ViaBTC",
  "pool_slug": "viabtc",
  "previous_block_hash": "00000000000000000000a3260453fefd759847499b5db36435d62f58b89d2df0",
  "reward_btc": "3.15460679",
  "reward_sats": 315460679,
  "size": 1640381,
  "timestamp": 1798474535,
  "tip_height": 982035,
  "total_fees_btc": "0.02960679",
  "total_fees_sats": 2960679,
  "tx_count": 3648,
  "url": "https://mempool.space/block/00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086",
  "version": 709361664,
  "vsize": 998353,
  "weight": 3993410
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hash` | The 64-character hexadecimal hash identifying this Bitcoin block. |
| `height` | The block height in the blockchain, starting at 0 for the genesis block. |
| `confirmations` | The number of confirmations the block has accumulated relative to the current tip height. |
| `in_best_chain` | Boolean flag indicating whether the block is currently part of the active best chain. |
| `pool_name` | The identified name of the mining pool that mined the block, such as ViaBTC. |
| `total_fees_sats` | Total transaction fees included in the block, measured in satoshis. |
| `reward_btc` | Total block reward including the subsidy and transaction fees, formatted as a decimal string in BTC. |
| `fee_range` | An array of fee rate percentiles across transactions in the block, measured in satoshis per virtual byte. |
| `tx_count` | The total number of transactions included in this block. |
| `timestamp` | Unix timestamp in seconds recording when the block was created according to its header. |

### Notes

- Provide either `hash` or `height` in the request body, but not both.
- The `hash` parameter accepts either a 64-character hexadecimal string or a full `https://mempool.space/block/<hash or height>` URL.
- To retrieve the individual transactions included within the block, query [mempool-space/block-transactions](block-transactions.md).
- To browse a sequential list of recent blocks rather than querying a single block, use [mempool-space/blocks](blocks.md).
- Data comes from mempool.space and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mempool-space/get-block.json`](../../../catalog/models/mempool-space/get-block.json) · Store page: https://www.sandbase.ai/model/mempool-space/get-block
