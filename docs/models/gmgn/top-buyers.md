# GMGN Top Buyers API: pricing, parameters and code examples

`gmgn/top-buyers` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Ftop-buyers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Sniper/early-buyer analysis for a token.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftop-buyers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Ftop-buyers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/top-buyers", "address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/top-buyers', {'address_param': '9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/top-buyers", {
  "address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"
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
	result, err := c.Run(ctx, "gmgn/top-buyers", sandbase.Params{
		"address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/top-buyers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `address_param` | string | yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}\|[1-9A-HJ-NP-Za-km-z]{32,44})$.  |

## Details

The GMGN Top Buyers API returns the first 70 buyers of a token and their current holding status, including whether they have held, bought more, sold, or transferred their balance. It requires a token contract address and an optional blockchain identifier.

### Use cases

- Identify whether early token snipers have completely dumped or are still holding their positions.
- Track the platforms and bot tools used by initial buyers via wallet tags.
- Calculate retention metrics for the first wave of buyers using aggregate hold and sold counts.
- Detect coordinated early wallets that transferred tokens rather than selling on decentralized exchanges.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/top-buyers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}/[1-9A-HJ-NP-Za-km-z]{32,44})$. |
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
  "buyer_count": 69,
  "buyers": [
    {
      "maker_token_tags": [
        "sniper"
      ],
      "status": "sold_part",
      "tags": [
        "photon"
      ],
      "wallet_address": "HyYNVYmnFmi87NsQqWzLJhUTPBKQUfgfhdbBa554nMFF"
    }
  ],
  "chain": "sol",
  "holder_count": 69,
  "observed_at_ms": 1798474569135,
  "source_url": "https://gmgn.ai/sol/token/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
  "status": {
    "bought_more": 0,
    "bought_rate": 0.875762,
    "hold": 0,
    "holding_rate": 4.14201e-07,
    "sold": 65,
    "sold_part": 2,
    "top_10_holder_rate": 0.3121,
    "transfered": 0
  },
  "top70_sniper_hold_rate": 4.134e-07
}
```

### Response fields

| Field | Meaning |
|---|---|
| `buyer_count` | Total count of early buyers analyzed in the response, capped at 70. |
| `buyers[].wallet_address` | Public address of the early buyer wallet. |
| `buyers[].status` | Current position state of the buyer wallet, such as sold, sold_part, hold, bought_more, or transfered. |
| `buyers[].maker_token_tags[]` | Labels indicating the wallet's interaction type with this token, such as sniper. |
| `buyers[].tags[]` | Known wallet or execution platform identifiers, such as photon. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when this data snapshot was collected. |
| `status.sold` | Number of tracked early buyers who have sold their entire token balance. |
| `status.top_10_holder_rate` | Fraction of the total supply held by the top 10 holders at the time of observation. |
| `top70_sniper_hold_rate` | Proportion of tokens still held by identified snipers among the first 70 buyers. |

### Notes

- Addresses must be Base58-encoded for Solana and Tron, or 0x-prefixed 40-character hex strings for EVM chains.
- The chain parameter defaults to sol and also accepts eth, base, bsc, tron, and monad.
- The endpoint evaluates up to the first 70 buyers; for full ownership breakdowns across all wallets, consult [gmgn/token-holders](token-holders.md).
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/top-buyers.json`](../../../catalog/models/gmgn/top-buyers.json) · Store page: https://www.sandbase.ai/model/gmgn/top-buyers
