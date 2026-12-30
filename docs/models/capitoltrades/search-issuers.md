# Capitol Trades Search Issuers API: pricing, parameters and code examples

`capitoltrades/search-issuers` · data API · Capitol Trades · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/capitol-trades.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=capitoltrades%2Fsearch-issuers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need an issuer_id for a company or ticker before filtering trades or reading the issuer.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Fsearch-issuers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Fsearch-issuers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "capitoltrades/search-issuers", "query": "apple"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('capitoltrades/search-issuers', {'query': 'apple'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("capitoltrades/search-issuers", {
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
	result, err := c.Run(ctx, "capitoltrades/search-issuers", sandbase.Params{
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

Same call via the path form: `POST /v1/api/capitoltrades/search-issuers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass the previous call's `next_cursor` (a page number) to continue.  |
| `query` | string | yes | Issuer name or ticker fragment, e.g. `apple`, `NVDA`.  |
| `page_size` | number |  | Default 15 (the site's typeahead size).  |

## Details

This endpoint searches for asset issuers such as public companies and funds by matching text against issuer names and ticker symbols. Each result includes the issuer ID, industry sector, market capitalization, latest closing price, and aggregated political trading statistics. It requires a text query and accepts optional pagination parameters.

### Use cases

- Look up an issuer_id using a company name or ticker symbol to prepare filters for trade searches.
- Inspect aggregated political trading statistics, such as trade counts and total volume, for specific companies.
- Retrieve current market capitalization and latest closing price figures for matched securities.
- Provide backend search functionality for an issuer search or ticker autocomplete interface.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/capitoltrades/search-issuers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "apple"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page; pass the previous call's `next_cursor` (a page number) to continue. |
| `page_size` | number | No | Default 15 (the site's typeahead size). |
| `query` | string | Yes | Issuer name or ticker fragment, e.g. `apple`, `NVDA`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "issuers": [
    {
      "c2iq": "B9LVU1B7",
      "country": "us",
      "issuer_id": "429789",
      "name": "Apple Inc",
      "performance": {
        "eod_price_count": 250,
        "latest_eod_price": {
          "close": 345.67,
          "date": "2026-12-24"
        },
        "mcap": 5026245788300,
        "mtd": null,
        "mtd_change": null,
        "qtd": null,
        "qtd_change": null,
        "trailing_1": null,
        "trailing_1_change": null,
        "trailing_30": null,
        "trailing_30_change": null,
        "trailing_365": null,
        "trailing_365_change": null,
        "trailing_7": null,
        "trailing_7_change": null,
        "trailing_90": null,
        "trailing_90_change": null,
        "wtd": null,
        "wtd_change": null,
        "ytd": null,
        "ytd_change": null
      },
      "relevance": 0.5555555555555556,
      "sector": "information-technology",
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
  ],
  "observed_at_ms": 1798474822869,
  "page": 1,
  "page_size": 15,
  "query": "apple",
  "total_items": 2,
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `issuers[].issuer_id` | Unique numeric identifier for the issuer, used to query specific issuer endpoints and filter trades. |
| `issuers[].ticker` | Trading ticker symbol and market identifier, formatted as ticker and country code (such as AAPL:US). |
| `issuers[].relevance` | Floating-point search score indicating how closely the issuer matched the query. |
| `issuers[].performance.latest_eod_price.close` | Most recent end-of-day closing share price as a decimal number. |
| `issuers[].performance.mcap` | Issuer market capitalization expressed as an integer in standard currency units. |
| `issuers[].stats.count_politicians` | Total count of unique politicians who have traded the issuer's securities. |
| `issuers[].stats.count_trades` | Total number of recorded political transactions involving the issuer. |
| `issuers[].stats.volume` | Total estimated dollar trading volume across all recorded political trades for this issuer. |
| `total_items` | Total number of matching issuer records across all available pages. |

### Notes

- Search matches partial text in both the issuer's legal name and its stock ticker.
- Pagination is 1-based; pass incremented integer values to `page` up to `total_pages`, with a default `page_size` of 15.
- Pass the returned `issuer_id` to [capitoltrades/get-issuer](get-issuer.md) to view company profiles or to [capitoltrades/search-trades](search-trades.md) to filter specific political transactions.
- Data comes from Capitol Trades and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/capitoltrades/search-issuers.json`](../../../catalog/models/capitoltrades/search-issuers.json) · Store page: https://www.sandbase.ai/model/capitoltrades/search-issuers
