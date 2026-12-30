# Valyu Market Movers Search API: pricing, parameters and code examples

`valyu/market-movers-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Fmarket-movers-search#inspect)

**Price:** variable (reference: $0.17) · **Modes:** sync

Find commodity prices and the day's top US stock gainers, losers, and most active names in natural language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.17)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fmarket-movers-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fmarket-movers-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/market-movers-search", "query": "US stocks top gainers today"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/market-movers-search', {'query': 'US stocks top gainers today'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/market-movers-search", {
  "query": "US stocks top gainers today"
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
	result, err := c.Run(ctx, "valyu/market-movers-search", sandbase.Params{
		"query": "US stocks top gainers today",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/market-movers-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "US stocks top gainers today".  |
| `max_num_results` | number |  | How many results to return, 1 to 7. Default 5. The price is the same for any count.  |
| `included_sources` | array |  | Datasets to search, from valyu/valyu-commodities, valyu/valyu-market-movers-US. Default: all of them.  |

## Details

The Valyu Market Movers Search API queries commodity prices and US stock market movers using natural-language requests. It returns ordered lists of top market movers or commodity quotes alongside relevance scores and source metadata. Requests require a search query and accept optional filters for target datasets and result counts.

### Use cases

- Identify the highest percentage gaining US stocks during the current trading session.
- Monitor active trading volume across US equity exchanges for breakout alerts.
- Retrieve daily price movement and quote summaries for global commodities.
- Track top market losers to analyze intraday sector-wide pullbacks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/market-movers-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "US stocks top gainers today"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "US stocks top gainers today". |
| `max_num_results` | number | No | How many results to return, 1 to 7. Default 5. The price is the same for any count. |
| `included_sources` | array<string> | No | Datasets to search, from valyu/valyu-commodities, valyu/valyu-market-movers-US. Default: all of them. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "query": "US stocks top gainers today",
  "results": [
    {
      "content": [
        {
          "change": 1.32,
          "datetime": "2026-12-28 11:08:00",
          "exchange": "NASDAQ",
          "high": 3.49,
          "last": 2.61,
          "low": 1.485,
          "mic_code": "XNMS",
          "name": "Hitek Global Inc.",
          "percent_change": 100,
          "symbol": "BDAI",
          "volume": 348932
        }
      ],
      "data_type": "structured",
      "id": "valyu/valyu-market-movers-US:Stock Top Gainers (Top 30)",
      "image_url": null,
      "length": 7284,
      "metadata": {
        "direction": "gainers",
        "market": "stocks",
        "outputsize": 30,
        "price_greater_than": null,
        "timestamp": "2026-12-28 16:08",
        "total_results": 30
      },
      "relevance_score": 0.97,
      "source": "valyu/valyu-market-movers-US",
      "source_type": "data",
      "title": "Stock Top Gainers (Top 30)",
      "url": "https://platform.valyu.ai/data-sources/valyu/valyu-market-movers-US/characteristics"
    }
  ],
  "results_by_source": {
    "proprietary": 1,
    "web": 0
  },
  "total_characters": 7284
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The plain-text search string submitted in the request. |
| `results[].content` | An array of structured quote entries or markdown text detailing price and volume movement. |
| `results[].content[].symbol` | The stock ticker symbol or instrument identifier. |
| `results[].content[].percent_change` | The asset's price change expressed as a percentage. |
| `results[].content[].datetime` | Timestamp of the price quote formatted as YYYY-MM-DD HH:MM:SS. |
| `results[].metadata.direction` | The direction of the movement tracked in the report, such as gainers or losers. |
| `results[].relevance_score` | A normalized score indicating how closely the result matches the query. |
| `results[].source` | The identifier of the underlying dataset, such as valyu/valyu-market-movers-US. |
| `total_characters` | The total character count across all returned result contents. |

### Notes

- The `max_num_results` parameter accepts integers from 1 to 7, defaulting to 5.
- Searches can be restricted to specific datasets by setting `included_sources` to 'valyu/valyu-commodities' or 'valyu/valyu-market-movers-US'.
- Individual result content is capped at 25,000 characters.
- For individual company fundamentals and comprehensive equity data, use [valyu/stocks-search](stocks-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.17 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/market-movers-search.json`](../../../catalog/models/valyu/market-movers-search.json) · Store page: https://www.sandbase.ai/model/valyu/market-movers-search
