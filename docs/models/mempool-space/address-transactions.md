# mempool.space Address Transactions API: pricing, parameters and code examples

`mempool-space/address-transactions` · data API · mempool.space · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mempool-space.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mempool-space%2Faddress-transactions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Listing payments into or out of an address, finding when it first or last moved funds, or paging through its full history.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Faddress-transactions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Faddress-transactions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mempool-space/address-transactions", "address_param": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mempool-space/address-transactions', {'address_param': '12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mempool-space/address-transactions", {
  "address_param": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S"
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
	result, err := c.Run(ctx, "mempool-space/address-transactions", sandbase.Params{
		"address_param": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mempool-space/address-transactions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `after_txid` | string |  | Return the confirmed transactions older than this one; pass the previous page's `next_after_txid`. Pattern: ^[0-9a-fA-F]{64}$.  |
| `address_param` | string | yes | Bitcoin mainnet address: base58 P2PKH (`1...`) or P2SH (`3...`), bech32 segwit v0 (`bc1q...`) or bech32m taproot (`bc1p...`); or a `https://mempool.space/address/<address>` URL. Checksums are verified; testnet…  |

## Details

This API returns the transaction history for a Bitcoin mainnet address in reverse chronological order, displaying transaction IDs, block confirmations, fees, and balance changes. It requires a valid Bitcoin address or mempool.space address URL, with an optional transaction ID for pagination.

### Use cases

- Audit incoming and outgoing payments for a specific Bitcoin address.
- Determine the exact block heights and timestamps of an address's recent activity.
- Track individual net satoshi balance changes caused by past transactions.
- Paginate through the complete historical transaction log of an active address.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mempool-space/address-transactions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Bitcoin mainnet address: base58 P2PKH (`1...`) or P2SH (`3...`), bech32 segwit v0 (`bc1q...`) or bech32m taproot (`bc1p...`); or a `https://mempool.space/address/<address>` URL. Checksums are verified; testnet addresses are rejected. Pattern: ^(?:[13][1-9A-HJ-NP-Za-km-z]{25,34}/[bB][cC]1[02-9ac-hj-np-zAC-HJ-NP-Z]{8,87}/https?://(?:www\.)?mempool\.space/\S*)$. |
| `after_txid` | string | No | Return the confirmed transactions older than this one; pass the previous page's `next_after_txid`. Pattern: ^[0-9a-fA-F]{64}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S",
  "after_txid": null,
  "api_url": "https://mempool.space/api/address/12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S/txs",
  "count": 50,
  "mempool_count": 0,
  "next_after_txid": "8f33ad7698c23c1ecaeea0133179d01894e6f6cad264e1c3715379fd9dda4e6a",
  "observed_at_ms": 1798477786377,
  "transactions": [
    {
      "block_height": 981831,
      "block_time": 1798374038,
      "confirmed": true,
      "fee_sats": 316,
      "input_count": 1,
      "net_btc": "0.00408999",
      "net_sats": 408999,
      "output_count": 2,
      "received_sats": 408999,
      "sent_sats": 0,
      "txid": "b676575ef56cb7a279292e5a70cf12a30d5a8ad9e882fcf449156c67f71d14c9",
      "vsize": 257
    }
  ],
  "url": "https://mempool.space/address/12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `address` | The normalized Bitcoin mainnet address queried. |
| `count` | The total number of transactions returned in the current page. |
| `next_after_txid` | The transaction ID to provide in after_txid to retrieve the next page of older confirmed transactions. |
| `transactions[].txid` | The 64-character hexadecimal transaction hash. |
| `transactions[].confirmed` | True if the transaction has been included in a block, or false if it is still in the mempool. |
| `transactions[].block_height` | The block number that confirmed the transaction. |
| `transactions[].block_time` | Unix timestamp in seconds recording when the confirming block was mined. |
| `transactions[].net_sats` | Net satoshi change for this address from the transaction, calculated as received minus sent. |

### Notes

- Accepts standard Bitcoin mainnet addresses (P2PKH, P2SH, SegWit v0, and Taproot) or mempool.space address URLs; testnet formats are rejected.
- The initial page lists unconfirmed transactions first followed by confirmed transactions up to 50 total rows.
- Paginate through older history by passing the previous page's next_after_txid value into after_txid.
- For complete input and output breakdowns of an individual transaction, use [mempool-space/get-transaction](get-transaction.md).
- Data comes from mempool.space and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mempool-space/address-transactions.json`](../../../catalog/models/mempool-space/address-transactions.json) · Store page: https://www.sandbase.ai/model/mempool-space/address-transactions
