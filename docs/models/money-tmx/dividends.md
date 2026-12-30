# TMX Money Dividends API: pricing, parameters and code examples

`money-tmx/dividends` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Fdividends#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need the dividend record of a TSX/TSXV stock or ETF.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fdividends#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fdividends#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/dividends", "symbol": "RY"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/dividends', {'symbol': 'RY'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/dividends", {
  "symbol": "RY"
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
	result, err := c.Run(ctx, "money-tmx/dividends", sandbase.Params{
		"symbol": "RY",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/dividends` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `batch` | number |  | Items per page.  |
| `symbol` | string | yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$.  |

## Details

The TMX Money Dividends API returns paginated historical dividend payment records for a given stock or ETF listed on the TSX or TSXV, ordered newest first. It requires a security symbol and accepts optional pagination parameters to control page index and batch size.

### Use cases

- Tracking historical distribution amounts and payment schedules for TSX and TSXV dividend payers.
- Auditing upcoming ex-dividend, record, and payable dates for portfolio cash-flow planning.
- Verifying currency and distribution changes over time for Canadian equity holdings.
- Determining if a specific security pays distributions or maintains a zero-dividend policy.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/dividends" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "RY"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `batch` | number | No | Items per page. |
| `page` | number | No | Page. |
| `symbol` | string | Yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "batch": 10,
  "count": 10,
  "dividends": [
    {
      "amount": 1.89,
      "currency": "CAD",
      "declaration_date": "2026-12-03",
      "ex_date": "2027-01-26",
      "payable_date": "2027-02-24",
      "record_date": "2027-01-26"
    }
  ],
  "has_next_page": true,
  "next_page": 2,
  "observed_at_ms": 1798477673345,
  "page": 1,
  "source_url": "https://money.tmx.com/en/quote/RY",
  "symbol": "RY"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | The queried security ticker symbol as formatted on TMX Money. |
| `dividends[].amount` | Cash distribution amount paid per share. |
| `dividends[].currency` | Three-letter ISO currency code of the distribution payment, such as CAD. |
| `dividends[].declaration_date` | Date the dividend was declared by the company board, formatted as YYYY-MM-DD. |
| `dividends[].ex_date` | First date the stock trades without the upcoming dividend payment, in YYYY-MM-DD format. |
| `dividends[].record_date` | Cutoff date by which shareholders must be officially registered to receive the payout, in YYYY-MM-DD format. |
| `dividends[].payable_date` | Date the dividend distribution is paid out to eligible shareholders, formatted as YYYY-MM-DD. |
| `has_next_page` | Boolean indicator showing if additional historical dividend records remain available. |
| `next_page` | Page number to query for the next batch of dividend results. |
| `observed_at_ms` | Unix timestamp in milliseconds when the dividend data was retrieved. |

### Notes

- Symbols follow TMX formatting such as standard TSX/TSXV tickers (RY, SHOP), share classes with dots (BAM.A), and US listings appended with :US.
- Pagination is handled via the `batch` and `page` request parameters, with `has_next_page` and `next_page` signaling further records.
- Querying a recognized security with no dividend payment history returns an empty `dividends` array, whereas invalid symbols return a not found response.
- Combine dividend history with price trends and corporate overviews using [money-tmx/price-history](price-history.md) and [money-tmx/company-profile](company-profile.md).
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/dividends.json`](../../../catalog/models/money-tmx/dividends.json) · Store page: https://www.sandbase.ai/model/money-tmx/dividends
