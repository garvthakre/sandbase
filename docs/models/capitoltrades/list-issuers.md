# Capitol Trades Issuer Directory API: pricing, parameters and code examples

`capitoltrades/list-issuers` · data API · Capitol Trades · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/capitol-trades.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=capitoltrades%2Flist-issuers#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which issuers Congress trades most, or browsing issuers by sector or market cap.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Flist-issuers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=capitoltrades%2Flist-issuers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "capitoltrades/list-issuers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('capitoltrades/list-issuers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("capitoltrades/list-issuers", {});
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
	result, err := c.Run(ctx, "capitoltrades/list-issuers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/capitoltrades/list-issuers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `mcap` | number |  | Market-cap bucket: 1 (>200B), 2 (10B-200B), 3 (2B-10B), 4 (300M-2B), 5 (<300M).  |
| `page` | number |  | 1-based page; pass the previous call's `next_cursor` (a page number) to continue.  |
| `sort` | string |  | Default `-countTrades`. Only `-countTrades` is verified live; the others follow the site's sort grammar.  |
| `sector` | string |  | GICS sector slug.  |
| `country` | string |  | ISO-2 country of the issuer.  |
| `tx_date` | string |  | Transaction-date window: `30d`, `90d`, `180d`, `365d`, `all`, or a range `YYYY-MM-DD,YYYY-MM-DD`.  |
| `issuer_state` | string |  | US state code of the issuer.  |

## Details

Returns a paginated list of company issuers ranked by congressional trading activity, including trade counts, politician counts, estimated volume, and recent price metrics. Requests can be filtered by country, US state, GICS sector, market capitalization bucket, and transaction date window.

### Use cases

- Identify the most traded corporate issuers among members of Congress over a given timeframe.
- Filter congressional trading activity to specific GICS sectors like information technology or health care.
- Analyze legislative stock trading in specific market capitalization tiers, such as mega-cap or small-cap companies.
- Inspect trading volume and politician counts for issuers headquartered in a specific US state.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/capitoltrades/list-issuers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | ISO-2 country of the issuer. |
| `issuer_state` | string | No | US state code of the issuer. |
| `mcap` | number | No | Market-cap bucket: 1 (>200B), 2 (10B-200B), 3 (2B-10B), 4 (300M-2B), 5 (<300M). |
| `page` | number | No | 1-based page; pass the previous call's `next_cursor` (a page number) to continue. |
| `sector` | string | No | GICS sector slug. |
| `sort` | string | No | Default `-countTrades`. Only `-countTrades` is verified live; the others follow the site's sort grammar. |
| `tx_date` | string | No | Transaction-date window: `30d`, `90d`, `180d`, `365d`, `all`, or a range `YYYY-MM-DD,YYYY-MM-DD`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "issuers": [
    {
      "c2iq": "B9LVU1B7",
      "country": "us",
      "issuer_id": "429789",
      "name": "Apple Inc",
      "performance": {
        "eod_price_count": 19,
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
  "observed_at_ms": 1798474819110,
  "page": 1,
  "total_count": 3125,
  "total_pages": 261,
  "url": "https://www.capitoltrades.com/issuers?page=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `issuers[].issuer_id` | Unique numeric identifier string for the issuer. |
| `issuers[].name` | Official company name of the issuer. |
| `issuers[].ticker` | Stock ticker symbol combined with country code, such as AAPL:US. |
| `issuers[].sector` | GICS industry sector slug for the company. |
| `issuers[].performance.mcap` | Market capitalization of the issuer in USD. |
| `issuers[].performance.latest_eod_price.close` | Most recent end-of-day closing stock price in USD. |
| `issuers[].stats.count_politicians` | Total count of unique politicians who reported transactions in this issuer. |
| `issuers[].stats.count_trades` | Total count of reported transactions for this issuer within the query window. |
| `issuers[].stats.volume` | Total estimated trading volume in USD. |
| `total_pages` | Total number of available pagination pages for the applied filters. |

### Notes

- Results return 12 issuers per page and are navigated using the 1-based `page` parameter.
- Market cap filtering via `mcap` requires bucket codes: 1 (>200B), 2 (10B-200B), 3 (2B-10B), 4 (300M-2B), or 5 (<300M).
- The `tx_date` parameter accepts predefined ranges (`30d`, `90d`, `180d`, `365d`, `all`) or custom date ranges formatted as `YYYY-MM-DD,YYYY-MM-DD`.
- To view full historical trades or detailed information for an individual company, use [capitoltrades/get-issuer](get-issuer.md) with `issuer_id`.
- Data comes from Capitol Trades and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/capitoltrades/list-issuers.json`](../../../catalog/models/capitoltrades/list-issuers.json) · Store page: https://www.sandbase.ai/model/capitoltrades/list-issuers
