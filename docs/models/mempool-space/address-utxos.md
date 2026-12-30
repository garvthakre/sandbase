# mempool.space Address Utxos API: pricing, parameters and code examples

`mempool-space/address-utxos` · data API · mempool.space · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mempool-space.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mempool-space%2Faddress-utxos#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Seeing which coins an address can still spend, their sizes and ages.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Faddress-utxos#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Faddress-utxos#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mempool-space/address-utxos", "address_param": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mempool-space/address-utxos', {'address_param': '12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mempool-space/address-utxos", {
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
	result, err := c.Run(ctx, "mempool-space/address-utxos", sandbase.Params{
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

Same call via the path form: `POST /v1/api/mempool-space/address-utxos` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows to return (1..500, default 100).  |
| `address_param` | string | yes | Bitcoin mainnet address: base58 P2PKH (`1...`) or P2SH (`3...`), bech32 segwit v0 (`bc1q...`) or bech32m taproot (`bc1p...`); or a `https://mempool.space/address/<address>` URL. Checksums are verified; testnet…  |

## Details

This API returns the list of unspent transaction outputs (UTXOs) belonging to a single Bitcoin mainnet address, ordered newest first. It requires a valid Bitcoin mainnet address or mempool.space address URL and accepts an optional limit parameter.

### Use cases

- Select specific unspent outputs to build and fund a new Bitcoin transaction.
- Audit the age and confirmation status of an address's spendable coins.
- Identify dust outputs or fragmented balances held by a specific address.
- Calculate aggregate unspent balances in both satoshis and full BTC.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mempool-space/address-utxos" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Bitcoin mainnet address: base58 P2PKH (`1...`) or P2SH (`3...`), bech32 segwit v0 (`bc1q...`) or bech32m taproot (`bc1p...`); or a `https://mempool.space/address/<address>` URL. Checksums are verified; testnet addresses are rejected. Pattern: ^(?:[13][1-9A-HJ-NP-Za-km-z]{25,34}/[bB][cC]1[02-9ac-hj-np-zAC-HJ-NP-Z]{8,87}/https?://(?:www\.)?mempool\.space/\S*)$. |
| `limit` | number | No | Rows to return (1..500, default 100). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S",
  "api_url": "https://mempool.space/api/address/12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S/utxo",
  "count": 100,
  "observed_at_ms": 1798477788101,
  "total_btc": "0.44821446",
  "total_count": 139,
  "total_sats": 44821446,
  "truncated": true,
  "url": "https://mempool.space/address/12cbQLTFMXRnSzktFkuoG3eHoMeFtpTu3S",
  "utxos": [
    {
      "block_height": 981831,
      "block_time": 1798374038,
      "confirmed": true,
      "txid": "b676575ef56cb7a279292e5a70cf12a30d5a8ad9e882fcf449156c67f71d14c9",
      "value_btc": "0.00408999",
      "value_sats": 408999,
      "vout": 0
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `address` | The queried Bitcoin mainnet address string. |
| `count` | The number of UTXO entries returned in this response. |
| `total_count` | The total number of unspent outputs currently held by the address. |
| `total_sats` | The sum of all unspent outputs held by the address, in satoshis. |
| `total_btc` | The sum of all unspent outputs held by the address, formatted as a decimal string in BTC. |
| `truncated` | Boolean indicating whether the returned UTXO list was limited and omits remaining outputs. |
| `utxos[].txid` | The 64-character hexadecimal transaction ID where this unspent output was created. |
| `utxos[].vout` | The zero-based index of the output within the parent transaction. |
| `utxos[].value_sats` | The value of this unspent output in satoshis. |
| `utxos[].confirmed` | Whether the output is included in a confirmed block on the Bitcoin blockchain. |

### Notes

- Accepts base58 (P2PKH, P2SH) and bech32/bech32m (segwit, taproot) Bitcoin mainnet addresses, or full mempool.space address URLs; testnet addresses are rejected.
- The upstream provider supports addresses with up to 500 UTXOs and returns an error for larger sets; use [mempool-space/get-address](get-address.md) instead if you only need the total balance.
- Addresses that have never transacted return a not-found status, while addresses that have spent all outputs return an empty `utxos` array.
- Data comes from mempool.space and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mempool-space/address-utxos.json`](../../../catalog/models/mempool-space/address-utxos.json) · Store page: https://www.sandbase.ai/model/mempool-space/address-utxos
