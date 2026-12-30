# TMX Money Company Profile API: pricing, parameters and code examples

`money-tmx/company-profile` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Fcompany-profile#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a symbol (from `search_symbols` or a money.tmx.com quote URL) and need the company's profile and key data.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fcompany-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fcompany-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/company-profile", "symbol": "SHOP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/company-profile', {'symbol': 'SHOP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/company-profile", {
  "symbol": "SHOP"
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
	result, err := c.Run(ctx, "money-tmx/company-profile", sandbase.Params{
		"symbol": "SHOP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/company-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Locale.  |
| `symbol` | string | yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$.  |

## Details

This API returns company or fund profile information alongside latest quote and valuation data for a specific financial symbol. It requires a valid symbol pattern matching TSX, TSXV, US listings, indexes, or currency pairs, with an optional locale selector.

### Use cases

- Displaying corporate contact details, industry classification, and business descriptions on equity research pages.
- Fetching valuation multiples and balance sheet ratios like P/E, EPS, and debt-to-equity for equity screening.
- Retrieving intraday session metrics such as moving averages, VWAP, and volume for a single ticker.
- Checking current dividend terms and yields for income-focused portfolio tracking.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/company-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "SHOP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Locale. |
| `symbol` | string | Yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "8488 Rozita Lee Ave,Bldg 3 Suite 100, Las Vegas, NV, US",
  "currency": "CAD",
  "datatype": "equity",
  "description": "Shopify provides essential internet infrastructure for commerce. Shopify's all-in-one platform makes it easier to start, run, and grow a business, powering s...",
  "dividend": {
    "amount": null,
    "currency": null,
    "ex_date": null,
    "frequency": null,
    "pay_date": null,
    "yield": null
  },
  "email": "IR@shopify.com",
  "employees": 8300,
  "exchange": {
    "code": "TSX",
    "name": "Toronto Stock Exchange",
    "short_name": "TSX"
  },
  "fundamentals": {
    "beta": 2.52254,
    "eps": 2.35,
    "market_cap": 311748154776,
    "market_cap_all_classes": 331768296713,
    "pe_ratio": 109.45,
    "price_to_book": 18.11,
    "price_to_cash_flow": 70.6,
    "return_on_assets": 14.32,
    "return_on_equity": 16.83,
    "shares_outstanding": 1208888455,
    "total_debt_to_equity": 0.01,
    "total_shares_outstanding": 1286522013
  },
  "industry": "Software & IT Services",
  "issue_type": "CS",
  "locale": "en",
  "name": "Shopify Inc. Class A Subordinate Voting Shares",
  "observed_at_ms": 1798477668183,
  "phone": "+1 613 241-2828 x1045",
  "qm_description": "Cloud Infrastructure & Internet Services",
  "quote": {
    "average_volume_30d": 1875785,
    "change": 1.72,
    "change_percent": 0.671455,
    "close": 257.88,
    "day200_moving_avg": 187.7974,
    "day50_moving_avg": 219.1054,
    "high": 264.2,
    "low": 255.72,
    "open": 256.78,
    "prev_close": 256.16,
    "price": 257.88,
    "volume": 431262,
    "vwap": 259.978345,
    "week52_high": 264.2,
    "week52_low": 129.01
  },
  "sec_type": "EQS",
  "sector": "Technology",
  "source_url": "https://money.tmx.com/en/quote/SHOP",
  "symbol": "SHOP",
  "website": "https://www.shopify.com"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `address` | Physical corporate headquarters address as a single text string. |
| `currency` | Three-letter ISO currency code for price and valuation values, such as CAD. |
| `employees` | Reported total employee count of the company. |
| `exchange.code` | Listing exchange code, such as TSX. |
| `fundamentals.pe_ratio` | Trailing price-to-earnings ratio. |
| `fundamentals.market_cap` | Total market capitalization for the share class in the specified currency. |
| `quote.price` | Latest traded price for the symbol in the session. |
| `quote.vwap` | Volume-weighted average price for the trading session. |
| `dividend.yield` | Annualized dividend yield, returning null if the company does not pay dividends. |
| `observed_at_ms` | Timestamp of the data observation expressed in epoch milliseconds. |

### Notes

- Symbols support Canadian tickers (SHOP, RY), US listings with `:US` suffix (SHOP:US), indexes with `^` prefix (^TSX), and FX pairs with `$` prefix ($CADUSD); locate tickers using [money-tmx/search-symbols](search-symbols.md).
- Setting `locale` to `fr` returns French localized field labels when available.
- Executive and director profiles are not provided in this payload; see [money-tmx/insider-transactions](insider-transactions.md) for officer and director disclosures.
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/company-profile.json`](../../../catalog/models/money-tmx/company-profile.json) · Store page: https://www.sandbase.ai/model/money-tmx/company-profile
