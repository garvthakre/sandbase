# mempool.space Fees API: pricing, parameters and code examples

`mempool-space/fees` · data API · mempool.space · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mempool-space.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mempool-space%2Ffees#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Choosing a fee rate for a new transaction or judging whether a pending transaction's fee rate will confirm soon.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Ffees#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mempool-space%2Ffees#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mempool-space/fees"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mempool-space/fees', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mempool-space/fees", {});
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
	result, err := c.Run(ctx, "mempool-space/fees", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mempool-space/fees` with the body above minus `model`.

## Details

This API returns recommended Bitcoin transaction fee rates in satoshis per virtual byte across multiple confirmation targets, along with up to eight projected blocks based on current mempool state. It requires no request body or query parameters.

### Use cases

- Selecting an appropriate fee rate for a new Bitcoin transaction based on target confirmation speed.
- Evaluating whether an unconfirmed transaction fee rate is high enough to be included in upcoming blocks.
- Powering dynamic fee selection interfaces (economy, standard, priority) in non-custodial wallet applications.
- Tracking congestion and fee rate trends across projected blocks prior to broadcasting bulk transactions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mempool-space/fees" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://mempool.space/api/v1/fees/recommended",
  "economy_fee": 1,
  "fastest_fee": 2,
  "half_hour_fee": 1,
  "hour_fee": 1,
  "minimum_fee": 1,
  "observed_at_ms": 1798474925513,
  "projected_block_count": 8,
  "projected_blocks": [
    {
      "index": 0,
      "max_fee_rate": 1004.81,
      "median_fee_rate": 1,
      "min_fee_rate": 0.17,
      "total_fees_btc": "0.01603022",
      "total_fees_sats": 1603022,
      "tx_count": 4179,
      "vsize": 997943
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `fastest_fee` | Recommended fee rate for inclusion in the next block, measured in sat/vB. |
| `half_hour_fee` | Recommended fee rate for inclusion within approximately three blocks (30 minutes), measured in sat/vB. |
| `hour_fee` | Recommended fee rate for inclusion within approximately six blocks (one hour), measured in sat/vB. |
| `minimum_fee` | Minimum fee rate accepted for node relay into the mempool, measured in sat/vB. |
| `observed_at_ms` | Unix timestamp in milliseconds when the fee calculation was captured. |
| `projected_blocks[].index` | Zero-based order of the projected block relative to the tip, where 0 is the expected next block. |
| `projected_blocks[].median_fee_rate` | Median fee rate of transactions assigned to the projected block, measured in sat/vB. |
| `projected_blocks[].tx_count` | Total number of transactions packed into the projected block. |
| `projected_blocks[].vsize` | Total transaction volume in the projected block, measured in virtual bytes (vB). |
| `projected_blocks[].total_fees_sats` | Sum of all transaction fees contained in the projected block, denominated in satoshis. |

### Notes

- Requests require no input parameters and return live estimates that adjust continuously as transactions enter or leave the mempool.
- All fee rate values are represented in satoshis per virtual byte (sat/vB).
- To retrieve aggregate mempool statistics such as total memory usage and transaction count, refer to [mempool-space/mempool](mempool.md).
- Data comes from mempool.space and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mempool-space/fees.json`](../../../catalog/models/mempool-space/fees.json) · Store page: https://www.sandbase.ai/model/mempool-space/fees
