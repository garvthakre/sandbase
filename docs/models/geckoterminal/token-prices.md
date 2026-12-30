# GeckoTerminal Token Prices API: pricing, parameters and code examples

`geckoterminal/token-prices` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Ftoken-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Cheap batch price check; one call for a whole watchlist on one network.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Ftoken-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Ftoken-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/token-prices", "addresses": ["Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk", "So11111111111111111111111111111111111111112"], "network": "solana"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/token-prices', {'addresses': ['Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk', 'So11111111111111111111111111111111111111112'], 'network': 'solana'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/token-prices", {
  "addresses": [
    "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
    "So11111111111111111111111111111111111111112"
  ],
  "network": "solana"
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
	result, err := c.Run(ctx, "geckoterminal/token-prices", sandbase.Params{
		"addresses": []any{"Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk", "So11111111111111111111111111111111111111112"},
		"network": "solana",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/geckoterminal/token-prices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `network` | string | yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$.  |
| `addresses` | array | yes | 1 to 30 token addresses on `network`.  |

## Details

This endpoint returns current USD pricing, market capitalization, 24-hour volume, 24-hour percentage price changes, and total liquidity reserves for multiple tokens on a single network. It requires a target network identifier and an array of 1 to 30 token contract addresses.

### Use cases

- Refresh spot prices and 24-hour price changes across a user's multi-token portfolio on a single network.
- Track aggregate liquidity reserves and trading volumes for custom watchlist tokens.
- Detect unlisted or unsupported token addresses by evaluating which items fail to return pricing data.
- Display compact price summaries in decentralized wallet interfaces without querying individual token endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/token-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"addresses": ["Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk", "So11111111111111111111111111111111111111112"], "network": "solana"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `addresses` | array<string> | Yes | 1 to 30 token addresses on `network`. |
| `network` | string | Yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "missing": [],
  "network": "solana",
  "observed_at_ms": 1798477759339,
  "prices": [
    {
      "address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
      "h24_price_change_percentage": "-6.361485358965223",
      "h24_volume_usd": "1447278.05017393",
      "market_cap_usd": "113097088.79721147",
      "price_usd": "0.113103834081406347032754929578518256441938427057458205161945335",
      "total_reserve_in_usd": "2396584.440709474507039688647142540926400795624215488482312630825474870424706"
    }
  ],
  "source_url": "https://api.geckoterminal.com/api/v2/simple/networks/solana/token_price/Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk,So11111111111111111111111111111111111111..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of token records successfully priced and returned in the prices array. |
| `missing` | An array of requested token addresses that could not be priced or found on the network. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the pricing data was recorded. |
| `prices[].address` | The on-chain contract address of the priced token. |
| `prices[].price_usd` | The current spot price of the token represented in USD as a string formatted decimal. |
| `prices[].market_cap_usd` | The calculated market capitalization of the token in USD as a numeric string. |
| `prices[].h24_volume_usd` | The total 24-hour trading volume for the token across liquidity pools in USD as a numeric string. |
| `prices[].h24_price_change_percentage` | The percentage change in token price over the trailing 24 hours as a signed decimal string. |
| `prices[].total_reserve_in_usd` | The combined value of pooled token reserves across decentralized exchange pools in USD as a numeric string. |

### Notes

- Each request accepts a minimum of 1 and a maximum of 30 token addresses per call, all belonging to the specified network.
- Valid network identifiers such as `solana`, `eth`, and `base` can be retrieved using [geckoterminal/list-networks](list-networks.md).
- Addresses that cannot be priced appear in the `missing` array; if none of the requested tokens can be priced, the endpoint returns a `not_found` status.
- For full token metadata or individual pool listings rather than batch prices, refer to [geckoterminal/token](token.md) and [geckoterminal/token-pools](token-pools.md).
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/token-prices.json`](../../../catalog/models/geckoterminal/token-prices.json) · Store page: https://www.sandbase.ai/model/geckoterminal/token-prices
