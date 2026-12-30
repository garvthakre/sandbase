# GMGN Dev Created Tokens API: pricing, parameters and code examples

`gmgn/dev-created-tokens` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Fdev-created-tokens#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Developer history: what else a token's creator (token_detail.creator_address) has launched.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fdev-created-tokens#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fdev-created-tokens#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/dev-created-tokens", "creator_address": "9n9ckqBDS6QPQCZiynLQZoBuYubdXDyCoaNSZZ2Jau2U"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/dev-created-tokens', {'creator_address': '9n9ckqBDS6QPQCZiynLQZoBuYubdXDyCoaNSZZ2Jau2U'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/dev-created-tokens", {
  "creator_address": "9n9ckqBDS6QPQCZiynLQZoBuYubdXDyCoaNSZZ2Jau2U"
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
	result, err := c.Run(ctx, "gmgn/dev-created-tokens", sandbase.Params{
		"creator_address": "9n9ckqBDS6QPQCZiynLQZoBuYubdXDyCoaNSZZ2Jau2U",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gmgn/dev-created-tokens` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `limit` | number |  | Maximum tokens returned.  |
| `creator_address` | string | yes | Wallet address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}\|[1-9A-HJ-NP-Za-km-z]{32,44})$.  |

## Details

This API returns the creation history and aggregate performance metrics for tokens deployed by a specific developer wallet. It requires a target chain slug and the creator's wallet address, with an optional result limit.

### Use cases

- Check a developer wallet's previous token launches before buying a newly created token.
- Evaluate a creator's historical track record by inspecting their all-time high token market cap.
- Identify serial launchpad deployers by tracking launch counts and launchpad platforms.
- Flag rug-pull risks by comparing a developer's total created tokens against their open trading ratios.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/dev-created-tokens" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"chain": "sol", "creator_address": "9n9ckqBDS6QPQCZiynLQZoBuYubdXDyCoaNSZZ2Jau2U"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `chain` | string | No | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol. |
| `creator_address` | string | Yes | Wallet address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}/[1-9A-HJ-NP-Za-km-z]{32,44})$. |
| `limit` | number | No | Maximum tokens returned. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ath_token": {
    "address": "moonBBvd7A8WSGQTtC1DxvTwMqE6fGanPbexR57myv5",
    "market_cap": 5795.1162,
    "name": "M0ON",
    "symbol": "M0ON"
  },
  "chain": "sol",
  "count": 1,
  "creator_address": "9n9ckqBDS6QPQCZiynLQZoBuYubdXDyCoaNSZZ2Jau2U",
  "inner_count": 1,
  "last_create_timestamp": 1798474555,
  "observed_at_ms": 1798477655954,
  "open_count": 0,
  "open_ratio": 0,
  "source_url": "https://gmgn.ai/sol/address/9n9ckqBDS6QPQCZiynLQZoBuYubdXDyCoaNSZZ2Jau2U",
  "tokens": [
    {
      "address": "moonBBvd7A8WSGQTtC1DxvTwMqE6fGanPbexR57myv5",
      "ath_market_cap": 5795.1162,
      "biggest_pool": "GEqKdmgstgnr1JpH1ykqQgzLMDJ6rrcTUuv2u9TqqBTC",
      "bundler_rate": 0,
      "chain": "sol",
      "create_timestamp": 1798474555,
      "cto_flag": false,
      "holders": 4,
      "is_open": false,
      "is_pump": false,
      "launchpad_platform": "ray_launchpad",
      "logo": "https://gmgn.ai/external-res/375eeaa73287c7a49bb92d455abf238e_v2.webp",
      "market_cap": 1777.4418,
      "pool_liquidity": 229.53822034572,
      "source_url": "https://gmgn.ai/sol/token/moonBBvd7A8WSGQTtC1DxvTwMqE6fGanPbexR57myv5",
      "swap_1h": 207,
      "symbol": "M0ON",
      "total_fee": 1.021648117,
      "volume_1h": 6821.11164108
    }
  ],
  "total_count": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ath_token.address` | Contract address of the creator's historical token that reached the highest market capitalization. |
| `ath_token.market_cap` | Highest market capitalization achieved by any token created by this wallet, expressed in USD. |
| `total_count` | Total number of tokens deployed by this creator address on the specified chain. |
| `tokens[].address` | On-chain contract or mint address of the deployed token. |
| `tokens[].market_cap` | Current market capitalization of the token in USD. |
| `tokens[].pool_liquidity` | Total liquidity available in the token's primary pool, valued in USD. |
| `tokens[].volume_1h` | Trading volume executed for the token over the last 1 hour in USD. |
| `tokens[].create_timestamp` | Unix timestamp in seconds recording when the token contract was created. |
| `tokens[].launchpad_platform` | Identifier of the platform or factory where the token was launched, such as ray_launchpad. |

### Notes

- The creator_address parameter must be base58 for Solana and Tron, or 0x-prefixed hex for EVM chains like Ethereum, Base, and BSC.
- You can retrieve creator addresses for specific tokens using the [gmgn/token-detail](token-detail.md) API.
- Results can be restricted using the optional limit parameter.
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/dev-created-tokens.json`](../../../catalog/models/gmgn/dev-created-tokens.json) · Store page: https://www.sandbase.ai/model/gmgn/dev-created-tokens
