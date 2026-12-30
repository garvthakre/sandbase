# Valyu Stocks Search API: pricing, parameters and code examples

`valyu/stocks-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Fstocks-search#inspect)

**Price:** variable (reference: $0.12) · **Modes:** sync

Find stock price data for companies on global exchanges in natural language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.12)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fstocks-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fstocks-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/stocks-search", "query": "Apple AAPL stock price"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/stocks-search', {'query': 'Apple AAPL stock price'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/stocks-search", {
  "query": "Apple AAPL stock price"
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
	result, err := c.Run(ctx, "valyu/stocks-search", sandbase.Params{
		"query": "Apple AAPL stock price",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/stocks-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "Apple AAPL stock price".  |
| `max_num_results` | number |  | How many results to return, 1 to 10. Default 5. The price is the same for any count.  |

## Details

Valyu Stocks Search retrieves global equity price records and quote metadata using natural-language queries. Requests accept a text prompt specifying a company or ticker and an optional limit on returned results. The API outputs matching quotes ordered by relevance with exchange and session details.

### Use cases

- Looking up current equity prices and session statuses using plain-language company names.
- Resolving company names to their official ticker symbols and primary exchange listings.
- Checking intraday stock quote timestamps and pricing currencies for financial dashboards.
- Retrieving provisional market quotes to monitor active trading session status.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/stocks-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Apple AAPL stock price"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "Apple AAPL stock price". |
| `max_num_results` | number | No | How many results to return, 1 to 10. Default 5. The price is the same for any count. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "query": "Apple AAPL stock price",
  "results": [
    {
      "content": 343.63,
      "data_type": "structured",
      "id": "valyu/valyu-stocks:8874a88c",
      "image_url": null,
      "length": 6,
      "metadata": {
        "adjustment_basis": "raw",
        "adjustment_mode": "none",
        "canonical_symbol": "AAPL",
        "capture_time": "2026-12-28T16:24:12.957365+00:00",
        "currency": "USD",
        "exchange": "NASDAQ",
        "instrument_type": "stock",
        "is_official_session_close": false,
        "is_provisional": true,
        "latest_completed_session": null,
        "name": "Apple Inc.",
        "provider_symbol": "AAPL",
        "quote_kind": "realtime_or_latest_available",
        "session_status": "provisional_intraday",
        "ticker": "AAPL",
        "timestamp": "2026-12-28 16:24"
      },
      "relevance_score": 0.97,
      "source": "valyu/valyu-stocks",
      "source_type": "data",
      "title": "Current price of AAPL",
      "url": "https://platform.valyu.ai/data-sources/valyu/valyu-stocks/characteristics"
    }
  ],
  "results_by_source": {
    "proprietary": 1,
    "web": 0
  },
  "total_characters": 6
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].content` | The recorded stock price numeric value. |
| `results[].metadata.ticker` | The trading ticker symbol associated with the company, such as AAPL. |
| `results[].metadata.exchange` | The exchange venue where the security is traded, such as NASDAQ. |
| `results[].metadata.currency` | The three-letter currency code in which the price is quoted, such as USD. |
| `results[].metadata.capture_time` | The ISO 8601 UTC timestamp indicating when the quote was recorded. |
| `results[].metadata.session_status` | The state of the market session during capture, such as provisional_intraday. |
| `results[].relevance_score` | A numerical ranking from 0 to 1 measuring search query relevance. |
| `total_characters` | The combined character length across all returned result content values. |

### Notes

- The max_num_results parameter limits output between 1 and 10 results and defaults to 5.
- Search queries accept plain text combining company names, ticker symbols, and descriptive terms.
- For corporate disclosures or broader trading volume shifts, consult [valyu/filings-search](filings-search.md) and [valyu/market-movers-search](market-movers-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.12 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/stocks-search.json`](../../../catalog/models/valyu/stocks-search.json) · Store page: https://www.sandbase.ai/model/valyu/stocks-search
