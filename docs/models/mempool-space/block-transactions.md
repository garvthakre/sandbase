# mempool.space Block Transactions API: pricing, parameters and code examples

`mempool-space/block-transactions` · data API · mempool.space · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mempool-space.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mempool-space%2Fblock-transactions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Listing what a block contains or finding its coinbase transaction.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fblock-transactions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fblock-transactions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mempool-space/block-transactions", "hash": "00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mempool-space/block-transactions', {'hash': '00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mempool-space/block-transactions", {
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
	result, err := c.Run(ctx, "mempool-space/block-transactions", sandbase.Params{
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

Same call via the path form: `POST /v1/api/mempool-space/block-transactions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `hash` | string |  | Block hash (64 hex characters) or a `https://mempool.space/block/<hash or height>` URL. return `hash` or `height`, not both. Pattern: ^(?:[0-9a-fA-F]{64}\|https?://(?:www\.)?mempool\.space/\S*)$.  |
| `height` | number |  | Block height (0 = genesis). return `hash` or `height`, not both.  |
| `start_index` | number |  | Position of the first transaction (multiple of 25, default 0); pass the previous page's `next_start_index`.  |

## Details

This API returns a paginated list of compact transaction summaries for a Bitcoin block in execution order. It requires either a 64-character block hash (or block URL) or a block height, and supports an optional start index parameter for pagination.

### Use cases

- Identifying the coinbase transaction and miner payout for a mined block.
- Auditing the order and inclusion of transactions within a block.
- Collecting transaction IDs, fees, and sizes across a block without downloading full script payloads.
- Iterating through all transactions in high-volume blocks to compute aggregate fee metrics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mempool-space/block-transactions" \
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
| `start_index` | number | No | Position of the first transaction (multiple of 25, default 0); pass the previous page's `next_start_index`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://mempool.space/api/block/00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086/txs/0",
  "count": 25,
  "hash": "00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086",
  "height": 982028,
  "next_start_index": 25,
  "observed_at_ms": 1798477790966,
  "start_index": 0,
  "transactions": [
    {
      "fee_sats": 0,
      "index": 0,
      "input_count": 1,
      "is_coinbase": true,
      "output_count": 4,
      "total_output_btc": "3.15460679",
      "total_output_sats": 315460679,
      "txid": "e26d8cf508b8ebda95923530602f7e32c1b8ca735a811f22fa763ccf85d1d632",
      "vsize": 347,
      "weight": 1388
    }
  ],
  "tx_count": 3648,
  "url": "https://mempool.space/block/00000000000000000000473b59b53a84a0af3b9c2cd13f868adda949b5842086"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `hash` | The 64-character hexadecimal hash of the block. |
| `height` | The sequential height of the block on the Bitcoin mainnet. |
| `tx_count` | The total number of transactions contained in the block. |
| `next_start_index` | The offset to provide as start_index in the next request to fetch the subsequent page of transactions. |
| `transactions[].txid` | The 64-character hexadecimal transaction identifier. |
| `transactions[].is_coinbase` | True if the transaction is the block reward and fee collection transaction, otherwise false. |
| `transactions[].fee_sats` | Transaction fee paid to miners, measured in satoshis (0 for coinbase transactions). |
| `transactions[].vsize` | The virtual size of the transaction, expressed in virtual bytes (vB). |
| `transactions[].total_output_sats` | The sum of all output values in the transaction, denominated in satoshis. |

### Notes

- Supply either `hash` or `height` in the request, but not both.
- Transactions are returned in pages of 25; pass `next_start_index` as the `start_index` parameter to retrieve the next set.
- For complete input and output details, such as spent UTXOs and recipient addresses, pass `transactions[].txid` to [mempool-space/get-transaction](get-transaction.md).
- Data comes from mempool.space and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mempool-space/block-transactions.json`](../../../catalog/models/mempool-space/block-transactions.json) · Store page: https://www.sandbase.ai/model/mempool-space/block-transactions
