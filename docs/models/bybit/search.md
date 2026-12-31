# Bybit Symbol Search API: pricing, parameters and code examples

`bybit/search` · data API · Bybit · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bybit.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bybit%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to turn a ticker, coin or company name into Bybit symbol names: USDT_PERPETUAL.KORUUSDT -> KORUUSDT for `prices`/`instrument`/`klines`, SPOT.BTCUSDT -> BTCUSDT for `spot_klines`/`tickers`, rwa stocks ->…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bybit%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bybit/search", "query": "KORU"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bybit/search', {'query': 'KORU'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bybit/search", {
  "query": "KORU"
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
	result, err := c.Run(ctx, "bybit/search", sandbase.Params{
		"query": "KORU",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bybit/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Query.  |
| `locale` | string |  | Site locale for localized index names, e.g. en, en-us, pt-br. Pattern: ^[a-z]{2}(-[a-z]{2})?$.  |

## Details

This API performs a global search across Bybit instruments, products, and articles, returning matched symbols across perpetuals, spot markets, tokenized stocks, and TradFi. It requires a search query string and accepts an optional locale code to localize results.

### Use cases

- Resolving user-entered ticker names or company titles into valid Bybit trading symbols.
- Discovering supported product types for an asset across spot, perpetuals, or TradFi markets.
- Obtaining exact trading pair symbols required to query downstream market data endpoints.
- Retrieving direct Bybit platform URLs and instrument descriptions for searched assets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bybit/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "KORU"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Site locale for localized index names, e.g. en, en-us, pt-br. Pattern: ^[a-z]{2}(-[a-z]{2})?$. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 7,
  "hits": [
    {
      "description": "Korn Ferry",
      "index": "rwa-stocks-items",
      "name": "KFY",
      "object_id": "6723",
      "symbol": "KFY-US",
      "tags": [],
      "type": "TradFi",
      "url": "https://www.bybit.com/stocks/KFY-US/"
    }
  ],
  "indexes": [
    {
      "hits": 1,
      "index": "rwa-stocks-items"
    }
  ],
  "locale": "en",
  "observed_at_ms": 1798474648098,
  "query": "KORU",
  "source_url": "https://www.bybit.com/x-api/fht/global-search/api/v3/search?locale=en&query=KORU"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of search hits returned across all matching categories. |
| `hits[].description` | Full name or brief text description of the matched instrument or asset. |
| `hits[].index` | Internal search category index where the match was located, such as perps-items or rwa-stocks-items. |
| `hits[].name` | Display name or standard market pair identifier for the item. |
| `hits[].object_id` | Internal unique identifier or market-prefixed symbol used by Bybit. |
| `hits[].symbol` | Trading symbol string used when requesting market data for this instrument. |
| `hits[].type` | Instrument category or contract classification, such as USDT_PERPETUAL or TradFi. |
| `hits[].url` | Full URL pointing to the asset's page or trading interface on Bybit. |
| `indexes[].hits` | Count of matching results within a specific category index. |
| `observed_at_ms` | Unix millisecond timestamp recording when the search results were generated. |

### Notes

- The optional `locale` parameter accepts language tags matching the pattern `^[a-z]{2}(-[a-z]{2})?$` (such as `en` or `pt-br`).
- If no matches exist for a query, the endpoint returns a `count` of 0 and an empty `hits` list.
- Pass the retrieved `hits[].symbol` into endpoints like [bybit/prices](prices.md) or [bybit/klines](klines.md) to fetch live and historical market data.
- Data comes from Bybit and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bybit/search.json`](../../../catalog/models/bybit/search.json) · Store page: https://www.sandbase.ai/model/bybit/search
