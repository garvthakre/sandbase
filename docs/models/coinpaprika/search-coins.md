# CoinPaprika Search Coins API: pricing, parameters and code examples

`coinpaprika/search-coins` · data API · CoinPaprika · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/coinpaprika.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=coinpaprika%2Fsearch-coins#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding CoinPaprika coin_id slugs (like 'btc-bitcoin') for a token name or ticker symbol.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=coinpaprika%2Fsearch-coins#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=coinpaprika%2Fsearch-coins#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "coinpaprika/search-coins", "query": "bitcoin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('coinpaprika/search-coins', {'query': 'bitcoin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("coinpaprika/search-coins", {
  "query": "bitcoin"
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
	result, err := c.Run(ctx, "coinpaprika/search-coins", sandbase.Params{
		"query": "bitcoin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/coinpaprika/search-coins` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum currency matches to return (1..50).  |
| `query` | string | yes | Search text (coin name or symbol, e.g. 'bitcoin').  |

## Details

This API searches for cryptocurrencies by name or ticker symbol and returns matching assets with their unique identifiers. Each result provides the CoinPaprika coin ID, display name, ticker symbol, asset type, and market rank. It requires a search string (`query`) and optionally accepts a maximum result count (`limit`).

### Use cases

- Resolve a user-provided ticker symbol or token name to its CoinPaprika coin ID.
- Power autocomplete and search dropdowns in portfolio trackers or trading dashboards.
- Distinguish between native layer-1 coins and wrapped tokens sharing similar names.
- Retrieve asset identifier slugs needed to fetch price data from downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/coinpaprika/search-coins" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "bitcoin"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum currency matches to return (1..50). |
| `query` | string | Yes | Search text (coin name or symbol, e.g. 'bitcoin'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "currencies": [
    {
      "id": "btc-bitcoin",
      "is_active": true,
      "is_new": false,
      "name": "Bitcoin",
      "rank": 1,
      "symbol": "BTC",
      "type": "coin"
    }
  ],
  "observed_at_ms": 1798474770769,
  "query": "bitcoin",
  "source_url": "https://api.coinpaprika.com/v1/search/?q=bitcoin&c=currencies&limit=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of currency matches returned in this response. |
| `currencies[]` | Array of cryptocurrency objects matching the search query. |
| `currencies[].id` | Unique CoinPaprika identifier slug for the asset, such as 'btc-bitcoin'. |
| `currencies[].name` | Full name of the cryptocurrency. |
| `currencies[].symbol` | Uppercase ticker symbol for the cryptocurrency. |
| `currencies[].rank` | Market capitalization rank of the asset. |
| `currencies[].type` | Asset type classification, typically 'coin' or 'token'. |
| `currencies[].is_active` | Boolean flag indicating whether the asset is currently active and tracked. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the search query was executed. |

### Notes

- The `limit` parameter accepts integer values from 1 to 50 to control the maximum number of matches returned.
- The `query` parameter matches against both complete asset names and abbreviated ticker symbols.
- You can pass the returned `currencies[].id` into [coinpaprika/coin-ticker](coin-ticker.md) for price quotes or [coinpaprika/coin-detail](coin-detail.md) for complete project metadata.
- Data comes from CoinPaprika and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/coinpaprika/search-coins.json`](../../../catalog/models/coinpaprika/search-coins.json) · Store page: https://www.sandbase.ai/model/coinpaprika/search-coins
