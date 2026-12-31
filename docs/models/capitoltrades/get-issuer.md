# Capitol Trades Issuer Details API: pricing, parameters and code examples

`capitoltrades/get-issuer` · data API · Capitol Trades · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/capitol-trades.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=capitoltrades%2Fget-issuer#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an issuer_id (from search_issuers, list_issuers or a trade row) or a pasted issuer URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Fget-issuer#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Fget-issuer#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "capitoltrades/get-issuer", "issuer_id": "429789"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('capitoltrades/get-issuer', {'issuer_id': '429789'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("capitoltrades/get-issuer", {
  "issuer_id": "429789"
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
	result, err := c.Run(ctx, "capitoltrades/get-issuer", sandbase.Params{
		"issuer_id": "429789",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/capitoltrades/get-issuer` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively, a pasted `https://www.capitoltrades.com/issuers/{issuer_id}` URL.  |
| `issuer_id` | string |  | Numeric issuer id, e.g. `429789` (Apple). Pattern: ^[0-9]+$.  |

## Details

This API retrieves profile and performance data for a single security issuer. It returns company identifiers, sector classifications, politician trading statistics, and end-of-day price histories. Requests require either a numeric issuer ID or a Capitol Trades issuer URL.

### Use cases

- Look up company metadata and ticker symbols using an issuer ID from a trade record.
- Evaluate politician trading volume and unique politician counts for a specific public company.
- Retrieve end-of-day closing price series to correlate stock performance with politician transaction dates.
- Fetch trailing and period-to-date performance metrics such as YTD, MTD, and market capitalization.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/capitoltrades/get-issuer" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"issuer_id": "429789"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `issuer_id` | string | No | Numeric issuer id, e.g. `429789` (Apple). Pattern: ^[0-9]+$. |
| `url` | string | No | Alternatively, a pasted `https://www.capitoltrades.com/issuers/{issuer_id}` URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "c2iq": "B9LVU1B7",
  "country": "us",
  "issuer_id": "429789",
  "name": "Apple Inc",
  "observed_at_ms": 1798477735539,
  "performance": {
    "eod_price_count": 250,
    "eod_prices": [
      {
        "close": 345.67,
        "date": "2026-12-24"
      }
    ],
    "latest_eod_price": {
      "close": 345.67,
      "date": "2026-12-24"
    },
    "mcap": 5026245788300,
    "mtd": -8.33,
    "mtd_change": -0.0235,
    "qtd": 12.65,
    "qtd_change": 0.038,
    "trailing_1": 3.24,
    "trailing_1_change": 0.0095,
    "trailing_30": -12.87,
    "trailing_30_change": -0.0359,
    "trailing_365": 72.27,
    "trailing_365_change": 0.2643,
    "trailing_7": 3.66,
    "trailing_7_change": 0.0107,
    "trailing_90": 7.27,
    "trailing_90_change": 0.0215,
    "wtd": 7.91,
    "wtd_change": 0.0234,
    "ytd": 73.81,
    "ytd_change": 0.2715
  },
  "sector": "information-technology",
  "source": "bff.capitoltrades.com",
  "state": "ca",
  "stats": {
    "count_politicians": 61,
    "count_trades": 312,
    "date_first_traded": "2024-01-02",
    "date_last_traded": "2026-12-11",
    "volume": 57238860
  },
  "ticker": "AAPL:US",
  "url": "https://www.capitoltrades.com/issuers/429789"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `issuer_id` | Unique numeric identifier for the issuer. |
| `ticker` | Stock ticker symbol and country code formatted as TICKER:COUNTRY. |
| `sector` | Industry sector classification of the issuer. |
| `performance.mcap` | Total market capitalization value. |
| `performance.eod_prices[].date` | Trading day date for the closing price in YYYY-MM-DD format. |
| `performance.eod_prices[].close` | End-of-day closing price for the specified date. |
| `stats.count_politicians` | Total count of distinct politicians who have traded this issuer. |
| `stats.count_trades` | Total number of recorded trades made by politicians in this issuer. |
| `stats.volume` | Total estimated trade volume reported in USD. |
| `stats.date_last_traded` | Date of the most recently recorded politician trade in YYYY-MM-DD format. |

### Notes

- Requests accept either a numeric `issuer_id` or a complete issuer `url` pointing to `https://www.capitoltrades.com/issuers/{issuer_id}`.
- Issuer IDs can be located using [capitoltrades/search-issuers](search-issuers.md) or [capitoltrades/list-issuers](list-issuers.md).
- The `performance.eod_prices` array supplies historical closing prices, while trailing fields provide precalculated price change percentages for 1, 7, 30, 90, and 365-day windows.
- Data comes from Capitol Trades and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/capitoltrades/get-issuer.json`](../../../catalog/models/capitoltrades/get-issuer.json) · Store page: https://www.sandbase.ai/model/capitoltrades/get-issuer
