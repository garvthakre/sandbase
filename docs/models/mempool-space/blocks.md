# mempool.space Blocks API: pricing, parameters and code examples

`mempool-space/blocks` · data API · mempool.space · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mempool-space.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mempool-space%2Fblocks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Seeing the latest blocks and current chain height, who mined recent blocks, or scanning a height range.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fblocks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fblocks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mempool-space/blocks"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mempool-space/blocks', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mempool-space/blocks", {});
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
	result, err := c.Run(ctx, "mempool-space/blocks", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mempool-space/blocks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `start_height` | number |  | Highest block to return (default: the tip); pass the previous page's `next_start_height`.  |

## Details

This API returns a summary of up to 15 consecutive Bitcoin mainnet blocks in reverse chronological order. It starts at the current chain tip by default or at a specific block height if requested. Returned metrics for each block include hash, height, transaction count, block size, weight, reward, fees, and identified mining pool.

### Use cases

- Tracking the current Bitcoin chain tip and inspecting newly confirmed blocks.
- Auditing mining pool distribution and block share across recent blocks.
- Analyzing recent fee rate and transaction density trends per block.
- Paging backward through historical blockchain segments to scan block metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mempool-space/blocks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `start_height` | number | No | Highest block to return (default: the tip); pass the previous page's `next_start_height`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://mempool.space/api/v1/blocks",
  "blocks": [
    {
      "hash": "00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086",
      "height": 982028,
      "median_fee_rate": 2.05,
      "pool_name": "ViaBTC",
      "pool_slug": "viabtc",
      "reward_btc": "3.15460679",
      "reward_sats": 315460679,
      "size": 1640381,
      "timestamp": 1798474535,
      "total_fees_btc": "0.02960679",
      "total_fees_sats": 2960679,
      "tx_count": 3648,
      "url": "https://mempool.space/block/00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086",
      "weight": 3993410
    }
  ],
  "count": 15,
  "next_start_height": 982013,
  "observed_at_ms": 1798474923702,
  "start_height": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `blocks[].height` | Block height on the Bitcoin blockchain. |
| `blocks[].hash` | 64-character hexadecimal hash identifier of the block. |
| `blocks[].timestamp` | Unix epoch timestamp in seconds indicating when the block was mined. |
| `blocks[].tx_count` | Total number of transactions included in the block. |
| `blocks[].size` | Total size of the block in bytes. |
| `blocks[].weight` | Block weight expressed in weight units (WU). |
| `blocks[].pool_name` | Identified name of the mining pool that mined the block. |
| `blocks[].reward_sats` | Total block reward (subsidy plus transaction fees) in satoshis. |
| `blocks[].median_fee_rate` | Median transaction fee rate in satoshis per virtual byte (sat/vB). |
| `next_start_height` | Height of the next older block to provide as start_height when paginating backward. |

### Notes

- Results return up to 15 blocks per call ordered from newest to oldest.
- Omitting start_height causes the query to begin at the current active chain tip.
- To retrieve individual block header details or full transaction lists, query [mempool-space/get-block](get-block.md) or [mempool-space/block-transactions](block-transactions.md).
- Data comes from mempool.space and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mempool-space/blocks.json`](../../../catalog/models/mempool-space/blocks.json) · Store page: https://www.sandbase.ai/model/mempool-space/blocks
