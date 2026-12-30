# mempool.space Mempool API: pricing, parameters and code examples

`mempool-space/mempool` · data API · mempool.space · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mempool-space.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mempool-space%2Fmempool#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Gauging congestion: how many vbytes are queued above a given fee rate, or how large the backlog is.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fmempool#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Fmempool#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mempool-space/mempool"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mempool-space/mempool', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mempool-space/mempool", {});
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
	result, err := c.Run(ctx, "mempool-space/mempool", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mempool-space/mempool` with the body above minus `model`.

## Details

This endpoint returns current Bitcoin mempool backlog statistics, including unconfirmed transaction counts, total virtual size, aggregate fees, and virtual size distribution across fee-rate bands. It requires no input parameters and reflects real-time unconfirmed network state.

### Use cases

- Assess overall Bitcoin network congestion by measuring total unconfirmed transaction volume and aggregate vsize.
- Estimate transaction confirmation delays by checking how many vbytes are queued ahead in higher fee bands.
- Monitor total unconfirmed mining fees waiting in the mempool in both satoshis and BTC.
- Build mempool depth and fee rate distribution charts for blockchain dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mempool-space/mempool" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://mempool.space/api/mempool",
  "fee_bands": [
    {
      "max_fee_rate": null,
      "min_fee_rate": 500,
      "vsize": 0
    }
  ],
  "observed_at_ms": 1798474947429,
  "total_fee_btc": "0.06965952",
  "total_fee_sats": 6965952,
  "tx_count": 151076,
  "vsize": 42583081
}
```

### Response fields

| Field | Meaning |
|---|---|
| `tx_count` | Total count of unconfirmed transactions currently residing in the mempool. |
| `vsize` | Total virtual size of all unconfirmed transactions in the mempool, measured in virtual bytes (vB). |
| `total_fee_sats` | Cumulative fees of all pending transactions in the mempool, denominated in satoshis. |
| `total_fee_btc` | Cumulative fees of all pending transactions in the mempool, formatted as a decimal string in BTC. |
| `observed_at_ms` | Unix timestamp in milliseconds when the mempool metrics were captured. |
| `fee_bands[]` | List of fee-rate tiers showing the distribution of pending transaction volume across sat/vB ranges. |
| `fee_bands[].min_fee_rate` | Lower boundary of the fee-rate band in satoshis per virtual byte (sat/vB). |
| `fee_bands[].max_fee_rate` | Upper boundary of the fee-rate band in sat/vB, or null if the tier has no upper limit. |
| `fee_bands[].vsize` | Total virtual size in vbytes queued within this specific fee-rate bracket. |

### Notes

- This request takes no query parameters or request body; it always returns the latest snapshot of the mempool.
- The top fee band has a null `max_fee_rate`, representing all transactions paying at or above its `min_fee_rate` threshold.
- For recommended priority fee rates rather than raw backlog depths, use [mempool-space/fees](fees.md).
- Data comes from mempool.space and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mempool-space/mempool.json`](../../../catalog/models/mempool-space/mempool.json) · Store page: https://www.sandbase.ai/model/mempool-space/mempool
