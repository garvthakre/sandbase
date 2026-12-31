# mempool.space Transaction Details API: pricing, parameters and code examples

`mempool-space/get-transaction` · data API · mempool.space · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mempool-space.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mempool-space%2Fget-transaction#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Checking whether a payment confirmed and how deeply, who paid whom and how much, or the fee a transaction paid.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fget-transaction#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fget-transaction#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mempool-space/get-transaction", "txid": "f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mempool-space/get-transaction', {'txid': 'f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mempool-space/get-transaction", {
  "txid": "f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16"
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
	result, err := c.Run(ctx, "mempool-space/get-transaction", sandbase.Params{
		"txid": "f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mempool-space/get-transaction` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `txid` | string | yes | Transaction id (64 hex characters) or a `https://mempool.space/tx/<txid>` URL. Bitcoin mainnet only. Pattern: ^(?:[0-9a-fA-F]{64}\|https?://(?:www\.)?mempool\.space/\S*)$.  |

## Details

Returns complete details for a single Bitcoin mainnet transaction, including its confirmation status, block location, fee metrics, inputs, and outputs. It requires a 64-character hexadecimal transaction ID or a mempool.space transaction URL.

### Use cases

- Verify whether a payment has confirmed and calculate its current confirmation depth.
- Inspect the addresses, amounts, and script types associated with each input and output.
- Check the fee amount and effective fee rate paid by a transaction.
- Determine whether an unconfirmed transaction signals Replace-By-Fee (RBF).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mempool-space/get-transaction" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"txid": "f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `txid` | string | Yes | Transaction id (64 hex characters) or a `https://mempool.space/tx/<txid>` URL. Bitcoin mainnet only. Pattern: ^(?:[0-9a-fA-F]{64}/https?://(?:www\.)?mempool\.space/\S*)$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://mempool.space/api/tx/f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16",
  "block_hash": "00000000d1145790a8694403d4063f323d499e655c83426834d4ce2f8dd4a2ee",
  "block_height": 170,
  "block_time": 1231731025,
  "confirmations": 981866,
  "confirmed": true,
  "fee_btc": "0.00000000",
  "fee_rate_sat_vb": 0,
  "fee_sats": 0,
  "input_count": 1,
  "inputs": [
    {
      "address": null,
      "index": 0,
      "is_coinbase": false,
      "script_type": "p2pk",
      "sequence": 4294967295,
      "txid": "0437cd7f8525ceed2324359c2d0ba26006d92d856a9c20fa0241106ee5a597c9",
      "value_btc": "50.00000000",
      "value_sats": 5000000000,
      "vout": 0
    }
  ],
  "inputs_truncated": false,
  "is_coinbase": false,
  "locktime": 0,
  "observed_at_ms": 1798477798130,
  "output_count": 2,
  "outputs": [
    {
      "address": null,
      "index": 0,
      "script_hex": "4104ae1a62fe09c5f51b13905f07f06b99a2f7159b2225f374cd378d71302fa28414e7aab37397f554a7df5f142c21c1b7303b8a0626f1baded5c72a704f7e6cd84cac",
      "script_type": "p2pk",
      "value_btc": "10.00000000",
      "value_sats": 1000000000
    }
  ],
  "outputs_truncated": false,
  "rbf_signaling": false,
  "size": 275,
  "tip_height": 982035,
  "total_input_btc": "50.00000000",
  "total_input_sats": 5000000000,
  "total_output_btc": "50.00000000",
  "total_output_sats": 5000000000,
  "txid": "f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16",
  "url": "https://mempool.space/tx/f4184fc596403b9d638783cf57adfe4c75c605f6356fbc91338530e9831e9e16",
  "version": 1,
  "vsize": 275,
  "weight": 1100
}
```

### Response fields

| Field | Meaning |
|---|---|
| `confirmed` | Boolean indicating whether the transaction has been included in a block. |
| `confirmations` | Number of block confirmations relative to the current tip height. |
| `fee_sats` | Total mining fee paid by the transaction in satoshis. |
| `fee_rate_sat_vb` | Effective fee rate expressed in satoshis per virtual byte (sat/vB). |
| `inputs[].txid` | The transaction ID of the previous output spent by this input. |
| `inputs[].value_sats` | The value of the spent output in satoshis. |
| `outputs[].address` | Recipient Bitcoin address, or null if the script has no standard address representation. |
| `outputs[].value_sats` | Amount sent to this output in satoshis. |
| `rbf_signaling` | Boolean indicating whether the transaction opts into Replace-By-Fee via BIP125 sequence numbers. |

### Notes

- Accepts either a 64-character hex txid or a full `https://mempool.space/tx/<txid>` URL for Bitcoin mainnet.
- The `inputs` and `outputs` arrays are capped at 200 items each; check `inputs_truncated` and `outputs_truncated` to see if entries were omitted.
- To identify whether specific outputs were later spent and find the spending transactions, call [mempool-space/transaction-outspends](transaction-outspends.md).
- Data comes from mempool.space and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mempool-space/get-transaction.json`](../../../catalog/models/mempool-space/get-transaction.json) · Store page: https://www.sandbase.ai/model/mempool-space/get-transaction
