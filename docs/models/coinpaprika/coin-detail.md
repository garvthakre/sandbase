# CoinPaprika Coin Detail API: pricing, parameters and code examples

`coinpaprika/coin-detail` · data API · CoinPaprika · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinpaprika.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinpaprika%2Fcoin-detail#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching descriptive and technical metadata for a cryptocurrency by CoinPaprika coin_id.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinpaprika%2Fcoin-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinpaprika%2Fcoin-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinpaprika/coin-detail", "coin_id": "btc-bitcoin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinpaprika/coin-detail', {'coin_id': 'btc-bitcoin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinpaprika/coin-detail", {
  "coin_id": "btc-bitcoin"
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
	result, err := c.Run(ctx, "coinpaprika/coin-detail", sandbase.Params{
		"coin_id": "btc-bitcoin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinpaprika/coin-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `coin_id` | string | yes | CoinPaprika coin identifier (e.g. 'btc-bitcoin', 'eth-ethereum').  |

## Details

This API returns descriptive, organizational, and technical metadata for a specific cryptocurrency. It requires a CoinPaprika coin identifier, such as 'btc-bitcoin', passed in the request body. Returned data includes project descriptions, consensus mechanisms, hash algorithms, launch dates, and categorization tags.

### Use cases

- Populating an asset detail page with technical specifications, logos, and project background descriptions.
- Categorizing digital assets by consensus mechanism, hash algorithm, or organizational governance structure.
- Verifying basic project properties such as open-source status, hardware wallet support, and active trading status.
- Tracking historical milestones by referencing network launch dates and data availability ranges.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinpaprika/coin-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"coin_id": "btc-bitcoin"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `coin_id` | string | Yes | CoinPaprika coin identifier (e.g. 'btc-bitcoin', 'eth-ethereum'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Bitcoin (BTC) is a decentralized digital currency that enables peer-to-peer transactions without intermediaries, using blockchain technology to ensure securi...",
  "development_status": "Working product",
  "first_data_at": "2010-07-17T00:00:00Z",
  "hardware_wallet": true,
  "hash_algorithm": "SHA256",
  "id": "btc-bitcoin",
  "is_active": true,
  "is_new": false,
  "last_data_at": "2026-12-28T16:17:00Z",
  "logo": "https://static.coinpaprika.com/coin/btc-bitcoin/logo.png",
  "name": "Bitcoin",
  "observed_at_ms": 1798474770376,
  "open_source": true,
  "org_structure": "Decentralized",
  "proof_type": "Proof of Work",
  "rank": 1,
  "source_url": "https://api.coinpaprika.com/v1/coins/btc-bitcoin",
  "started_at": "2009-01-03T00:00:00Z",
  "symbol": "BTC",
  "tags": [
    "Cryptocurrency"
  ],
  "type": "coin"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique CoinPaprika identifier for the cryptocurrency asset. |
| `name` | The common display name of the cryptocurrency. |
| `symbol` | The uppercase ticker symbol representing the cryptocurrency. |
| `rank` | The numerical market rank of the cryptocurrency. |
| `description` | A text summary describing the cryptocurrency's architecture, functionality, and purpose. |
| `proof_type` | The consensus mechanism used by the network, such as 'Proof of Work'. |
| `hash_algorithm` | The cryptographic hashing algorithm used by the blockchain. |
| `started_at` | The ISO 8601 UTC timestamp indicating when the network or coin launched. |
| `tags[]` | A list of category labels and classifications assigned to the coin. |

### Notes

- The 'coin_id' parameter requires a CoinPaprika-specific identifier string, typically formatted as the symbol hyphenated with the name (e.g., 'btc-bitcoin').
- Timestamps such as 'started_at', 'first_data_at', and 'last_data_at' follow the ISO 8601 UTC format, whereas 'observed_at_ms' is represented in Unix milliseconds.
- To find the correct identifier for an asset, search by keyword using [coinpaprika/search-coins](search-coins.md).
- To retrieve current pricing, market cap, and volume for a coin, use [coinpaprika/coin-ticker](coin-ticker.md).
- Data comes from CoinPaprika and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinpaprika/coin-detail.json`](../../../catalog/models/coinpaprika/coin-detail.json) · Store page: https://www.sandbase.ai/model/coinpaprika/coin-detail
