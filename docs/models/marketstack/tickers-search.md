# Marketstack Tickers Search API: pricing, parameters and code examples

`marketstack/tickers-search` · data API · Marketstack · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/marketstack.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketstack%2Ftickers-search#inspect)

**Price:** variable (reference: $0.02) · **Modes:** sync

Resolve a company name or symbol fragment to Marketstack tickers, or list the tickers on one exchange, with flags for end-of-day and intraday coverage.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.02)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Ftickers-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketstack%2Ftickers-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketstack/tickers-search", "search": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketstack/tickers-search', {'search': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketstack/tickers-search", {
  "search": "AAPL"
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
	result, err := c.Run(ctx, "marketstack/tickers-search", sandbase.Params{
		"search": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketstack/tickers-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page, from 1 to 100. Default 100. The request costs the same whatever the row count.  |
| `offset` | number |  | Rows to skip for the next page. Default 0.  |
| `search` | string |  | Company name or symbol fragment, such as apple or AAPL.  |
| `exchange` | string |  | Only tickers on this exchange MIC, such as XNAS.  |

## Details

This endpoint returns a list of matching stock tickers alongside listing exchange details and data availability flags. It accepts an optional text string to search company names or symbol fragments, as well as an exchange MIC to restrict results. Pagination is controlled through standard limit and offset parameters.

### Use cases

- Resolve a partial company name or symbol fragment to standardized ticker symbols.
- List all available tickers listed on a specific stock exchange using its MIC.
- Check whether end-of-day or intraday price coverage is supported for a specific security.
- Identify the primary exchange code and name where an asset trades.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketstack/tickers-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"search": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `search` | string | No | Company name or symbol fragment, such as apple or AAPL. |
| `exchange` | string | No | Only tickers on this exchange MIC, such as XNAS. |
| `limit` | number | No | Rows per page, from 1 to 100. Default 100. The request costs the same whatever the row count. |
| `offset` | number | No | Rows to skip for the next page. Default 0. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "has_eod": true,
      "has_intraday": false,
      "name": "Apple Inc",
      "stock_exchange": {
        "acronym": "NASDAQ",
        "mic": "XNAS",
        "name": "NASDAQ - ALL MARKETS"
      },
      "ticker": "AAPL"
    }
  ],
  "pagination": {
    "count": 42,
    "limit": 100,
    "offset": 0,
    "total": 42
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].ticker` | The stock symbol or ticker identifier. |
| `data[].name` | The registered company or security name. |
| `data[].has_eod` | Boolean flag indicating whether end-of-day pricing data is available for this ticker. |
| `data[].has_intraday` | Boolean flag indicating whether intraday pricing data is available for this ticker. |
| `data[].stock_exchange.mic` | The four-letter Market Identifier Code (MIC) of the listing exchange, such as XNAS. |
| `data[].stock_exchange.name` | The full name of the listing exchange. |
| `pagination.limit` | The maximum number of ticker records returned per page. |
| `pagination.offset` | The number of records skipped before returning the current set of results. |
| `pagination.total` | The total count of matching records across all available pages. |

### Notes

- Pagination is controlled using the `limit` parameter (from 1 to 100, default 100) and `offset` (default 0).
- Valid exchange codes for the `exchange` parameter can be looked up using [marketstack/exchanges-list](exchanges-list.md).
- Searches that yield no matching securities return an empty `data` array with pagination counters set to zero.
- Pass the returned `ticker` value to [marketstack/prices-eod](prices-eod.md) for historical daily bars or [marketstack/tickers-detail](tickers-detail.md) for complete profile metadata.
- Data comes from Marketstack and is returned as the source publishes it.

### Pricing

$0.02 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketstack/tickers-search.json`](../../../catalog/models/marketstack/tickers-search.json) · Store page: https://www.sandbase.ai/model/marketstack/tickers-search
