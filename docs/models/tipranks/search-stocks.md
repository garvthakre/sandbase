# TipRanks Ticker Symbol Search API: pricing, parameters and code examples

`tipranks/search-stocks` · data API · TipRanks · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tipranks.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tipranks%2Fsearch-stocks#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a company name to its TipRanks ticker before get_stock, or find a non-US listing such as GB:0LQQ.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tipranks%2Fsearch-stocks#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tipranks%2Fsearch-stocks#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tipranks/search-stocks", "query": "apple"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tipranks/search-stocks', {'query': 'apple'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tipranks/search-stocks", {
  "query": "apple"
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
	result, err := c.Run(ctx, "tipranks/search-stocks", sandbase.Params{
		"query": "apple",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tipranks/search-stocks` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum results (default 10).  |
| `query` | string | yes | Company name or ticker, e.g. apple or AAPL.  |

## Details

This endpoint searches TipRanks for US and international stocks, ETFs, and funds matching a text query. It takes a company name or ticker string along with an optional result limit. Responses include matching ticker symbols, exchange venues, sectors, market capitalizations, follower counts, and TipRanks forecast URLs.

### Use cases

- Resolving a company name to its TipRanks ticker symbol prior to fetching detailed metrics with tipranks/get-stock.
- Looking up international listings and exchange prefixes such as GB:0LQQ.
- Powering an autocomplete or typeahead search bar in financial dashboards.
- Identifying active trading markets and sectors for a specific security.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tipranks/search-stocks" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "apple"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum results (default 10). |
| `query` | string | Yes | Company name or ticker, e.g. apple or AAPL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "observed_at_ms": 1798474681015,
  "query": "apple",
  "results": [
    {
      "category": "ticker",
      "followers": 193,
      "market": "Other OTC",
      "market_cap": 3010986,
      "name": "Apple iSports Group",
      "sector": "Consumer Cyclical",
      "ticker": "AAPI",
      "url": "https://www.tipranks.com/stocks/aapi/forecast"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search results returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds recorded when the search was executed. |
| `query` | The search term supplied in the request. |
| `results[].ticker` | The asset's ticker symbol formatted for use with TipRanks endpoints. |
| `results[].name` | The full company, fund, or ETF name. |
| `results[].market` | The exchange or trading market where the security is listed, such as NASDAQ, NYSE, or Other OTC. |
| `results[].sector` | The industry sector classification assigned to the company. |
| `results[].market_cap` | The total market capitalization of the asset in USD. |
| `results[].followers` | The number of TipRanks platform users tracking this security. |
| `results[].url` | The web URL to the asset's TipRanks stock forecast page. |

### Notes

- The query accepts partial or complete ticker symbols as well as company names.
- The limit parameter controls the maximum number of matches returned and defaults to 10.
- Use the returned results[].ticker values to query [tipranks/get-stock](get-stock.md) for detailed analyst ratings or [tipranks/get-price-history](get-price-history.md) for historical trading data.
- Data comes from TipRanks and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tipranks/search-stocks.json`](../../../catalog/models/tipranks/search-stocks.json) · Store page: https://www.sandbase.ai/model/tipranks/search-stocks
