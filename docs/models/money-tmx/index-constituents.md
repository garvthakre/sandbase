# TMX Money Index Constituents API: pricing, parameters and code examples

`money-tmx/index-constituents` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Findex-constituents#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need the members and weights of ^TSX (S&P/TSX Composite), ^TX60 (S&P/TSX 60) or another TMX index.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Findex-constituents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Findex-constituents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/index-constituents", "symbol": "^TSX"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/index-constituents', {'symbol': '^TSX'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/index-constituents", {
  "symbol": "^TSX"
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
	result, err := c.Run(ctx, "money-tmx/index-constituents", sandbase.Params{
		"symbol": "^TSX",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/index-constituents` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `symbol` | string | yes | Index symbol as on money.tmx.com, e.g. `^TSX`, `^TX60`, `^JX`. Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$.  |

## Details

This API returns the member holdings and aggregate key statistics for an S&P/TSX index, sorted from highest to lowest index weight. It requires an index symbol such as `^TSX` or `^TX60`, and accepts an optional limit parameter to restrict the number of returned constituents.

### Use cases

- Track the largest constituent holdings and relative weight distributions across Canadian benchmark indices.
- Monitor aggregate index performance metrics, including price returns, price-to-earnings ratios, and dividend yields.
- Verify whether a specific stock is currently a member of indices like the S&P/TSX Composite or S&P/TSX 60.
- Gather constituent lists to feed batch price or company data queries for portfolio replication.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/index-constituents" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "^TSX"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `symbol` | string | Yes | Index symbol as on money.tmx.com, e.g. `^TSX`, `^TX60`, `^JX`. Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "constituents": [
    {
      "exchange": "TSX",
      "name": "Royal Bank of Canada",
      "quoted_market_value": 363155106920,
      "rank": 1,
      "short_name": "Royal Bank Of Ca",
      "source_url": "https://money.tmx.com/en/quote/RY",
      "symbol": "RY",
      "weight": 7.182
    }
  ],
  "constituents_total": 208,
  "count": 50,
  "key_data": {
    "adj_market_cap": 5606349331473.17,
    "avg_constituent_market_cap": 26953602555.159,
    "dividend_yield": 2.1599302,
    "pb_ratio": 2.7141287,
    "pcf_ratio": 36.950314,
    "pe_ratio": 19.707481,
    "percent_weight_largest_constituent": 7.182,
    "prev_day_price_return": 0.526,
    "prev_month_price_return": 1.458,
    "prev_quarter_price_return": 0.637,
    "price_to_sales": 2.764803,
    "top10_holdings_adj_market_cap": 1925162593240,
    "ytd_price_return": 11.817
  },
  "observed_at_ms": 1798474596367,
  "source_url": "https://money.tmx.com/en/quote/^TSX",
  "symbol": "^TSX"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `constituents[].symbol` | Stock ticker symbol of the index constituent. |
| `constituents[].rank` | Position of the constituent in the index based on relative weight, starting at 1. |
| `constituents[].weight` | Percentage weight of the constituent inside the index. |
| `constituents[].quoted_market_value` | Total quoted market capitalization value for the constituent security. |
| `constituents_total` | Total count of constituents that make up the complete index. |
| `count` | Number of constituent records returned in the current response. |
| `key_data.adj_market_cap` | Total adjusted market capitalization of the entire index. |
| `key_data.pe_ratio` | Aggregate price-to-earnings ratio for the index. |
| `key_data.dividend_yield` | Aggregate dividend yield percentage for the index. |
| `observed_at_ms` | Timestamp when the index data was recorded, in Unix epoch milliseconds. |

### Notes

- Index symbols should match TMX conventions, such as `^TSX`, `^TX60`, or `^JX`; invalid or unrecognized symbols return `not_found`.
- The `limit` parameter sets the maximum number of constituents returned in the array, ordered by weight descending.
- To obtain detailed quotes or historical data for individual constituents returned by this endpoint, see [money-tmx/quotes](quotes.md) and [money-tmx/price-history](price-history.md).
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/index-constituents.json`](../../../catalog/models/money-tmx/index-constituents.json) · Store page: https://www.sandbase.ai/model/money-tmx/index-constituents
