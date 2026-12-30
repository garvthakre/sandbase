# Valyu Prediction Markets Search API: pricing, parameters and code examples

`valyu/prediction-markets-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Fprediction-markets-search#inspect)

**Price:** variable (reference: $0.1) · **Modes:** sync

Find Polymarket and Kalshi events with their current prices in natural language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.1)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fprediction-markets-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Fprediction-markets-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/prediction-markets-search", "query": "2028 presidential election winner"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/prediction-markets-search', {'query': '2028 presidential election winner'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/prediction-markets-search", {
  "query": "2028 presidential election winner"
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
	result, err := c.Run(ctx, "valyu/prediction-markets-search", sandbase.Params{
		"query": "2028 presidential election winner",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/prediction-markets-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "2028 presidential election winner".  |
| `max_num_results` | number |  | How many results to return, 1 to 10. Default 5. The price is the same for any count.  |
| `included_sources` | array |  | Datasets to search, from valyu/valyu-polymarket, valyu/valyu-kalshi. Default: all of them.  |

## Details

This API searches prediction market events and contract prices using natural-language queries. It returns ranked results from platforms such as Kalshi and Polymarket, including individual market contracts, bid/ask levels, and implied probabilities. Requests take a query string, an optional result limit from 1 to 10, and an optional list of source datasets.

### Use cases

- Track implied odds and probabilities for political elections and policy outcomes.
- Monitor trading volume and open interest across specific event contracts.
- Retrieve contract settlement rules and resolution criteria for active prediction markets.
- Compare bid, ask, and last-traded prices for binary contract outcomes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/prediction-markets-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "2028 presidential election winner"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "2028 presidential election winner". |
| `max_num_results` | number | No | How many results to return, 1 to 10. Default 5. The price is the same for any count. |
| `included_sources` | array<string> | No | Datasets to search, from valyu/valyu-polymarket, valyu/valyu-kalshi. Default: all of them. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "query": "2028 presidential election winner",
  "results": [
    {
      "content": {
        "category": "Elections",
        "close_time": "2029-11-07T15:00:00Z",
        "created_time": "2025-05-10T13:18:37Z",
        "data_as_of": "2026-12-28T16:22:52Z",
        "event_subtitle": "In 2028",
        "event_ticker": "KXPRESPERSON-28",
        "event_title": "2028 U.S. Presidential Election winner?",
        "implied_prob_summary": "PREDICTION-MARKET IMPLIED ODDS for '2028 U.S. Presidential Election winner?':\n  - 'Who will win the next presidential election?': Yes=0.6%, No=99.4% (resolve...",
        "index_version": "20261228T162233Z",
        "markets": [
          {
            "close_time": "2029-11-07T15:00:00Z",
            "expiration_time": null,
            "last_trade": 0.006,
            "open_interest": 3501834.46,
            "open_time": "2025-05-10T14:00:00Z",
            "outcomes": [
              {
                "ask": 0.007,
                "bid": 0.006,
                "outcome": "Yes",
                "price": 0.006,
                "probability_pct": 0.6
              }
            ],
            "price_as_of": "2026-12-28T16:24:18Z",
            "price_change_1h": null,
            "price_change_24h": 0,
            "price_change_7d": null,
            "price_status": "ok",
            "result": "",
            "settlement_ts": null,
            "status": "active",
            "strike": null,
            "subtitle": ":: Democratic",
            "ticker": "KXPRESPERSON-28-AOCA",
            "title": "Who will win the next presidential election?",
            "volume": 7955158.76,
            "volume_24h": 4115
          }
        ],
        "match_score": 0.98,
        "match_type": "exact",
        "mutually_exclusive": true,
        "price_status": "ok",
        "rules": "54 contracts, one per outcome; exactly one resolves Yes. Outcomes: Andy Beshear; Abdul El-Sayed; Alexandria Ocasio-Cortez; Abigail Spanberger; Byron Donalds;...",
        "series": "KXPRESPERSON",
        "status": "open",
        "strike_date": null,
        "total_open_interest": 25992966.87,
        "total_volume": 40031111.08,
        "url": "https://kalshi.com/events/KXPRESPERSON-28",
        "venue": "kalshi"
      },
      "data_type": "structured",
      "id": "valyu/valyu-kalshi:KXPRESPERSON-28",
      "image_url": null,
      "length": 9181,
      "metadata": {
        "data_as_of": "2026-12-28T16:22:52Z",
        "event_ticker": "KXPRESPERSON-28",
        "index_version": "20261228T162233Z",
        "market_count": 10,
        "match_score": 0.98,
        "match_type": "exact",
        "price_status": "ok",
        "query": "2028 presidential election winner",
        "source": "Kalshi",
        "total_open_interest": 25992966.87,
        "total_volume": 40031111.08,
        "venue": "kalshi"
      },
      "relevance_score": 0.97,
      "source": "valyu/valyu-kalshi",
      "source_type": "data",
      "title": "2028 U.S. Presidential Election winner?",
      "url": "https://kalshi.com/events/KXPRESPERSON-28"
    }
  ],
  "results_by_source": {
    "proprietary": 1,
    "web": 0
  },
  "total_characters": 9181
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].content.event_title` | The title describing the prediction market event. |
| `results[].content.rules` | Resolution rules and criteria defining how contracts in the event settle. |
| `results[].content.total_volume` | Combined trading volume across all market contracts associated with the event. |
| `results[].content.total_open_interest` | Combined open interest across all market contracts associated with the event. |
| `results[].content.markets[].outcomes[].price` | The current price of the contract outcome, expressed as a decimal between 0 and 1. |
| `results[].content.markets[].outcomes[].probability_pct` | The market-implied probability of the outcome occurring, expressed as a percentage. |
| `results[].content.markets[].volume_24h` | Trading volume for the specific contract over the past 24 hours. |
| `results[].relevance_score` | Numeric score indicating how closely the event matches the input search query. |

### Notes

- The max_num_results parameter accepts values between 1 and 10, defaulting to 5.
- Results can be restricted using included_sources with valyu/valyu-polymarket, valyu/valyu-kalshi, or both.
- Content fields are formatted in markdown and truncated to 25,000 characters per result.
- For macroeconomic data rather than prediction markets, see [valyu/economic-indicators-search](economic-indicators-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.1 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/prediction-markets-search.json`](../../../catalog/models/valyu/prediction-markets-search.json) · Store page: https://www.sandbase.ai/model/valyu/prediction-markets-search
