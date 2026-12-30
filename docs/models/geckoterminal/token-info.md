# GeckoTerminal Token Info API: pricing, parameters and code examples

`geckoterminal/token-info` · data API · GeckoTerminal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/geckoterminal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=geckoterminal%2Ftoken-info#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Due diligence on a token: socials, trust score, holder concentration, authorities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Ftoken-info#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=geckoterminal%2Ftoken-info#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "geckoterminal/token-info", "address_param": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk", "network": "solana"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('geckoterminal/token-info', {'address_param': 'Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk', 'network': 'solana'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("geckoterminal/token-info", {
  "address_param": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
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
	result, err := c.Run(ctx, "geckoterminal/token-info", sandbase.Params{
		"address_param": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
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

Same call via the path form: `POST /v1/api/geckoterminal/token-info` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `network` | string | yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$.  |
| `address_param` | string | yes | Token address (bare or `{network}_{address}`). Pattern: ^[A-Za-z0-9_.:-]+$.  |

## Details

This API retrieves metadata, audit signals, and trust metrics for a specific cryptocurrency token on a supported blockchain. It requires the network identifier and the token contract address. Returned data includes project socials, developer holdings, holder distribution tiers, contract authorities, and GeckoTerminal trust scores.

### Use cases

- Conducting automated due diligence to flag tokens with active mint or freeze authorities.
- Assessing holder concentration risks using top-tier distribution percentages.
- Displaying verified project links, descriptions, and icon assets inside a portfolio dashboard.
- Filtering out potential honeypots or unverified tokens before routing trade execution.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/geckoterminal/token-info" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"address_param": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk", "network": "solana"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `address_param` | string | Yes | Token address (bare or `{network}_{address}`). Pattern: ^[A-Za-z0-9_.:-]+$. |
| `network` | string | Yes | GeckoTerminal network id, e.g. `solana`, `eth`, `base`, `bsc` (see list_networks). Pattern: ^[A-Za-z0-9_-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
  "banner_image_url": "https://assets.geckoterminal.com/8wi3c53dm9ljorcso8wytz444aem",
  "categories": [
    "Letsbonkfun Launchpad"
  ],
  "coingecko_coin_id": "useless-3",
  "decimals": 6,
  "description": "",
  "developer_address": "ArfVe1K5gt5zsxzRCWSQeWc1rJSJjZzuuYxmvRh71mMQ",
  "developer_holding_percentage": "0.0",
  "discord_url": null,
  "farcaster_url": null,
  "freeze_authority": "no",
  "gt_category_ids": [
    "letsbonkfun-launchpad"
  ],
  "gt_score": 63.95535714285714,
  "gt_score_details": {
    "creation": 100,
    "holders": 62.5,
    "info": 100,
    "pool": 100,
    "transaction": 100
  },
  "gt_verified": true,
  "holders": {
    "count": 73595,
    "distribution_percentage": {
      "11_20": "11.9276",
      "21_40": "9.8981",
      "rest": "38.0202",
      "top_10": "40.1541"
    },
    "last_updated": "2026-12-28T17:08:28Z"
  },
  "id": "solana_Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
  "image": {
    "large": "https://coin-images.coingecko.com/coins/images/55684/large/coingeckoupdate.png?1755203747",
    "small": "https://coin-images.coingecko.com/coins/images/55684/small/coingeckoupdate.png?1755203747",
    "thumb": "https://coin-images.coingecko.com/coins/images/55684/thumb/coingeckoupdate.png?1755203747"
  },
  "image_url": "https://coin-images.coingecko.com/coins/images/55684/large/coingeckoupdate.png?1755203747",
  "is_honeypot": "unknown",
  "mint_authority": "no",
  "name": "USELESS COIN",
  "network": "solana",
  "observed_at_ms": 1798477753792,
  "source_url": "https://api.geckoterminal.com/api/v2/networks/solana/tokens/Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk/info",
  "symbol": "USELESS",
  "telegram_handle": null,
  "twitter_handle": null,
  "url": "https://www.geckoterminal.com/solana/tokens/Dz9mQ9NzkBcCsuGPFJ3r1bS4wgqKMHBPiVuniW8Mbonk",
  "websites": [
    "https://letsbonk.fun/token/dz9mq9nzkbccsugpfj3r1bs4wgqkmhbpivuniw8mbonk"
  ],
  "zora_url": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `gt_score` | Overall GeckoTerminal trust score for the token, represented as a numeric float on a scale up to 100. |
| `gt_score_details.holders` | Component score evaluating token holder distribution and count, rated out of 100. |
| `holders.count` | Total count of unique wallet addresses holding the token. |
| `holders.distribution_percentage.top_10` | Percentage of the total token supply held by the top 10 wallet addresses, formatted as a string. |
| `mint_authority` | Status indicating whether the contract maintains an active mint authority (e.g., 'no'). |
| `freeze_authority` | Status indicating whether the contract retains the authority to freeze token transfers (e.g., 'no'). |
| `developer_holding_percentage` | Percentage of the token supply held by the designated developer address, formatted as a string. |
| `is_honeypot` | Flag indicating honeypot detection status, such as 'unknown', 'yes', or 'no'. |
| `websites[]` | List of official website URLs associated with the token project. |

### Notes

- The `address_param` field accepts either a raw contract address or a composite string formatted as `{network}_{address}`.
- Valid network identifiers can be checked via the [geckoterminal/list-networks](list-networks.md) API.
- Requests for unrecognized token addresses or networks return a `not_found` error response.
- To retrieve active trading pairs or pool liquidity for the token, query [geckoterminal/token-pools](token-pools.md).
- Data comes from GeckoTerminal and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/geckoterminal/token-info.json`](../../../catalog/models/geckoterminal/token-info.json) · Store page: https://www.sandbase.ai/model/geckoterminal/token-info
