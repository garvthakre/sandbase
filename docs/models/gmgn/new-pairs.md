# GMGN New Pairs API: pricing, parameters and code examples

`gmgn/new-pairs` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Fnew-pairs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover tokens launched in the last minutes or hours.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fnew-pairs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fnew-pairs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/new-pairs"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/new-pairs', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/new-pairs", {});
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
	result, err := c.Run(ctx, "gmgn/new-pairs", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/new-pairs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `limit` | number |  | Maximum pairs.  |
| `period` | string |  | Look-back window.  |
| `exclude_honeypots` | boolean |  | Apply the site's not_honeypot filter.  |

## Details

Returns a snapshot of newly created trading pairs and token launches for a specified blockchain, ordered newest first. It includes pair and token contract addresses, launchpad platforms, open timestamps, and early market statistics. The request accepts parameters to select the chain, look-back duration, maximum result count, and honeypot filtering.

### Use cases

- Discover newly launched liquidity pools across decentralized exchanges as soon as they open.
- Filter out suspected honeypots to monitor only viable token deployments.
- Analyze launchpad distribution and token creation frequency on specific chains like Solana or Base.
- Trigger automated auditing pipelines immediately after a new token pair address is detected.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/new-pairs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `exclude_honeypots` | boolean | No | Apply the site's not_honeypot filter. |
| `limit` | number | No | Maximum pairs. |
| `period` | string | No | Look-back window. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chain": "sol",
  "count": 20,
  "observed_at_ms": 1798474556241,
  "pairs": [
    {
      "base_address": "moonBBvd7A8WSGQTtC1DxvTwMqE6fGanPbexR57myv5",
      "base_token": {
        "address": "moonBBvd7A8WSGQTtC1DxvTwMqE6fGanPbexR57myv5",
        "burn_ratio": 1,
        "burn_status": "burn",
        "creation_timestamp": 1798474555,
        "creator": "9n9ckqBDS6QPQCZiynLQZoBuYubdXDyCoaNSZZ2Jau2U",
        "is_honeypot": false,
        "launchpad_status": 0,
        "liquidity": 0,
        "logo": null,
        "market_cap": 0,
        "name": "M0ON",
        "price": 0,
        "price_change_percent_1h": 0,
        "progress": 0,
        "renounced_freeze_account": true,
        "renounced_mint": true,
        "social_links": {},
        "symbol": "M0ON",
        "total_supply": 1000000000,
        "volume": 0
      },
      "chain": "sol",
      "exchange": "ray_launchpad",
      "initial_liquidity": 0,
      "launchpad": "ray_launchpad",
      "launchpad_platform": "ray_launchpad",
      "open_timestamp": 1798474555,
      "pair_address": "GEqKdmgstgnr1JpH1ykqQgzLMDJ6rrcTUuv2u9TqqBTC",
      "quote_address": "So11111111111111111111111111111111111111112",
      "quote_reserve_usd": 0,
      "quote_symbol": "SOL",
      "source_url": "https://gmgn.ai/sol/token/moonBBvd7A8WSGQTtC1DxvTwMqE6fGanPbexR57myv5"
    }
  ],
  "period": "1h"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `pairs[].pair_address` | Contract address of the liquidity pair or market pool. |
| `pairs[].base_address` | Contract address of the newly launched base token. |
| `pairs[].base_token.name` | Full display name of the base token. |
| `pairs[].base_token.symbol` | Ticker symbol of the base token. |
| `pairs[].base_token.creator` | Wallet address of the account that created the token. |
| `pairs[].base_token.is_honeypot` | Boolean flag indicating whether the contract is identified as a honeypot. |
| `pairs[].base_token.renounced_mint` | Boolean flag showing whether the token's minting authority has been revoked. |
| `pairs[].launchpad_platform` | Name of the platform or launchpad where the pair was created (such as Pump.fun or ray_launchpad). |
| `pairs[].open_timestamp` | Unix timestamp in seconds when trading pair liquidity opened. |
| `pairs[].initial_liquidity` | Amount of initial liquidity deposited into the pool at creation time. |

### Notes

- Supported chain slugs include sol, eth, base, bsc, tron, and monad, with sol as the default.
- This endpoint returns a fixed snapshot without cursor- or page-based pagination.
- To retrieve deeper historical metrics or live trades for a discovered token, use [gmgn/token-detail](token-detail.md) or [gmgn/token-trades](token-trades.md).
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/new-pairs.json`](../../../catalog/models/gmgn/new-pairs.json) · Store page: https://www.sandbase.ai/model/gmgn/new-pairs
