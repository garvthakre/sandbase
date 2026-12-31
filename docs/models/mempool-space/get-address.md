# mempool.space Address Details API: pricing, parameters and code examples

`mempool-space/get-address` · data API · mempool.space · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mempool-space.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mempool-space%2Fget-address#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Checking an address's balance or whether it has received or spent anything.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fget-address#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fget-address#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mempool-space/get-address", "address_param": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mempool-space/get-address', {'address_param': '12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mempool-space/get-address", {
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
	result, err := c.Run(ctx, "mempool-space/get-address", sandbase.Params{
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

Same call via the path form: `POST /v1/api/mempool-space/get-address` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `address_param` | string | yes | Bitcoin mainnet address: base58 P2PKH (`1...`) or P2SH (`3...`), bech32 segwit v0 (`bc1q...`) or bech32m taproot (`bc1p...`); or a `https://mempool.space/address/<address>` URL. Checksums are verified; testnet…  |

## Details

Returns summary data for a single Bitcoin mainnet address, including confirmed on-chain balances, pending mempool changes, and transaction output counts. It takes a single Bitcoin address or a mempool.space address URL as input.

### Use cases

- Checking the current confirmed and pending balance of an address.
- Verifying whether a Bitcoin address has ever sent or received transactions.
- Monitoring pending balance changes introduced by unconfirmed mempool transactions.
- Identifying the script format and total lifetime transaction count of an address.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mempool-space/get-address" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Bitcoin mainnet address: base58 P2PKH (`1...`) or P2SH (`3...`), bech32 segwit v0 (`bc1q...`) or bech32m taproot (`bc1p...`); or a `https://mempool.space/address/<address>` URL. Checksums are verified; testnet addresses are rejected. Pattern: ^(?:[13][1-9A-HJ-NP-Za-km-z]{25,34}/[bB][cC]1[02-9ac-hj-np-zAC-HJ-NP-Z]{8,87}/https?://(?:www\.)?mempool\.space/\S*)$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S",
  "address_type": "p2pkh",
  "api_url": "https://mempool.space/api/address/12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S",
  "balance_btc": "0.44821446",
  "balance_sats": 44821446,
  "chain": {
    "balance_btc": "0.44821446",
    "balance_sats": 44821446,
    "funded_btc": "0.44821446",
    "funded_sats": 44821446,
    "funded_txo_count": 139,
    "spent_btc": "0.00000000",
    "spent_sats": 0,
    "spent_txo_count": 0,
    "tx_count": 136
  },
  "mempool": {
    "balance_btc": "0.00000000",
    "balance_sats": 0,
    "funded_btc": "0.00000000",
    "funded_sats": 0,
    "funded_txo_count": 0,
    "spent_btc": "0.00000000",
    "spent_sats": 0,
    "spent_txo_count": 0,
    "tx_count": 0
  },
  "observed_at_ms": 1798477792189,
  "pending_balance_btc": "0.44821446",
  "pending_balance_sats": 44821446,
  "tx_count": 136,
  "url": "https://mempool.space/address/12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `address` | The normalized Bitcoin mainnet address. |
| `address_type` | The script type of the address, such as p2pkh, p2sh, or bech32 variations. |
| `balance_sats` | Confirmed on-chain balance in satoshis. |
| `balance_btc` | Confirmed on-chain balance formatted as an exact BTC decimal string. |
| `chain.funded_txo_count` | Total number of transaction outputs sent to this address that are confirmed on-chain. |
| `chain.spent_sats` | Total value of all confirmed transaction outputs spent from this address, in satoshis. |
| `mempool.balance_sats` | Net satoshi balance change represented by unconfirmed transactions currently in the mempool. |
| `pending_balance_sats` | Combined total balance in satoshis, accounting for both confirmed on-chain funds and unconfirmed mempool activity. |
| `tx_count` | Total number of confirmed and unconfirmed transactions associated with this address. |

### Notes

- Accepts standard mainnet addresses (P2PKH, P2SH, SegWit v0, and Taproot) or complete mempool.space address URLs; testnet formats are rejected.
- Addresses that have never been referenced in any on-chain or mempool transaction return a not_found error.
- To retrieve individual transaction details or spendable coins, query [mempool-space/address-transactions](address-transactions.md) or [mempool-space/address-utxos](address-utxos.md).
- Data comes from mempool.space and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mempool-space/get-address.json`](../../../catalog/models/mempool-space/get-address.json) · Store page: https://www.sandbase.ai/model/mempool-space/get-address
