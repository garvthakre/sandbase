# GMGN Community Messages API: pricing, parameters and code examples

`gmgn/community-messages` · data API · GMGN · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gmgn.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gmgn%2Fcommunity-messages#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Sentiment and chatter around a token.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fcommunity-messages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gmgn%2Fcommunity-messages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gmgn/community-messages", "address_param": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gmgn/community-messages', {'address_param': '9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gmgn/community-messages", {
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
	result, err := c.Run(ctx, "gmgn/community-messages", sandbase.Params{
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

Same call via the path form: `POST /v1/api/gmgn/community-messages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `chain` | string |  | Chain slug as gmgn.ai uses it in its URLs (sol, eth, base, bsc, tron, monad). Default sol.  |
| `limit` | number |  | Messages per page.  |
| `continuation` | string |  | Opaque cursor from a previous call's `next_continuation`; omit for the first page.  |
| `address_param` | string | yes | Token contract/mint address on `chain`: base58 for sol/tron, 0x-prefixed hex for EVM chains. Pattern: ^(0x[0-9a-fA-F]{40}\|[1-9A-HJ-NP-Za-km-z]{32,44})$.  |

## Details

This API retrieves public community discussion messages posted on a specific token's page, ordered from newest to oldest. It requires the token contract or mint address and accepts an optional chain slug, page limit, and pagination cursor. Each message includes poster metadata such as handle, social verification, follower counts, and their current trading position or realized profit in the token.

### Use cases

- Track real-time social sentiment and community chatter for newly launched or trending tokens.
- Identify commentary from key opinion leaders (KOLs) or users with large follower counts discussing a token.
- Evaluate whether posters commenting on a token currently hold a position or have realized profit.
- Surface pinned or highlighted community discussions using the top message field.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gmgn/community-messages" \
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
| `continuation` | string | No | Opaque cursor from a previous call's `next_continuation`; omit for the first page. |
| `limit` | number | No | Messages per page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
  "chain": "sol",
  "count": 10,
  "messages": [
    {
      "content": "hmmm",
      "created_at": "2026-12-21T16:32:55Z",
      "display_name": "DryLiquidRig",
      "follower_count": 0,
      "id": "gmgn_01MACQ5V1Y2W90B79M1AVKR4MW",
      "is_blue_verified": false,
      "is_kol": false,
      "like_count": 0,
      "media_url": null,
      "realized_profit": 0,
      "reply_count": 0,
      "source": "gmgn",
      "token_balance": 0,
      "unrealized_profit": 0,
      "user_twitter_url": null,
      "username": "DryLiquidRig",
      "wallet_address": "B2CUaH6SAmmueDv2teqXcmtBUhwcPqgwWQ4rx4ipYZwJ"
    }
  ],
  "next_continuation": null,
  "observed_at_ms": 1798474558909,
  "source_url": "https://gmgn.ai/sol/token/9BB6NFEcjBCtnNLFko2FqVQBq8HHM13kCyYcdQbgpump",
  "top_message": {
    "content": "fartcoin szn",
    "created_at": "2026-09-21T05:19:29Z",
    "display_name": "gout",
    "follower_count": 63,
    "id": "gmgn_01M316FBE4DMJCT3K1ADZF839N",
    "is_blue_verified": false,
    "is_kol": false,
    "like_count": 0,
    "media_url": null,
    "realized_profit": -0.008565099159888186,
    "reply_count": 0,
    "source": "gmgn",
    "token_balance": 0,
    "unrealized_profit": 0,
    "user_twitter_url": "https://x.com/goutgot",
    "username": "goutgot",
    "wallet_address": "7bXnN71eW3hEyww7ViQjgsBWdhCZUL2op3PELApCMtW3"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `messages[].id` | Unique identifier for the community post. |
| `messages[].content` | Text body of the community message. |
| `messages[].created_at` | Timestamp when the message was posted, formatted in ISO 8601 UTC. |
| `messages[].wallet_address` | On-chain wallet address of the user who published the post. |
| `messages[].is_kol` | Boolean flag indicating whether the poster is recognized as a key opinion leader. |
| `messages[].realized_profit` | Net realized profit earned by the poster on this token, denominated in the native chain currency. |
| `messages[].token_balance` | Current token balance held by the poster's wallet. |
| `top_message` | Object containing the pinned or top-ranked message for the token page, matching the message object structure. |
| `next_continuation` | Opaque cursor string to pass into subsequent calls for pagination, or null if there are no more pages. |

### Notes

- The `address_param` parameter accepts base58 strings for Solana and Tron, or 0x-prefixed hex addresses for EVM chains like Ethereum, Base, and BSC.
- Pagination is handled via cursors: pass the value of `next_continuation` into the `continuation` parameter of the next request.
- You can inspect detailed financial metrics and token status alongside social sentiment using [gmgn/token-detail](token-detail.md) or analyze poster trading behavior with [gmgn/wallet-profile](wallet-profile.md).
- Data comes from GMGN and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gmgn/community-messages.json`](../../../catalog/models/gmgn/community-messages.json) · Store page: https://www.sandbase.ai/model/gmgn/community-messages
