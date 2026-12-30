# TMX Money Insider Transactions API: pricing, parameters and code examples

`money-tmx/insider-transactions` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Finsider-transactions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need who the insiders (directors, officers, major holders) of a TSX/TSXV company are and what they traded.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Finsider-transactions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Finsider-transactions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/insider-transactions", "symbol": "SHOP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/insider-transactions', {'symbol': 'SHOP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/insider-transactions", {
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
	result, err := c.Run(ctx, "money-tmx/insider-transactions", sandbase.Params{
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

Same call via the path form: `POST /v1/api/money-tmx/insider-transactions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows returned (newest first).  |
| `months` | number |  | Look-back window in months.  |
| `symbol` | string | yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$.  |

## Details

This API returns SEDI insider trading records for Canadian-listed equities, covering transactions by directors, senior officers, and major shareholders. Each record details trade dates, transaction types, execution prices, quantities, and post-trade holdings. Requests require a ticker symbol and accept optional parameters to configure the look-back window and row limits.

### Use cases

- Tracking open-market stock purchases and sales by corporate executives to evaluate insider sentiment.
- Identifying active directors and officers of a TSX or TSXV issuer based on recent reporting history.
- Monitoring equity compensation activity, including option exercises and share plan dispositions.
- Auditing changes in beneficial ownership stakes and resulting share balances following regulatory disclosures.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/insider-transactions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "SHOP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows returned (newest first). |
| `months` | number | No | Look-back window in months. |
| `symbol` | string | Yes | Symbol as shown on money.tmx.com: TSX/TSXV ticker (SHOP, RY, BAM.A), `:US` for a US listing (SHOP:US), `^` for an index (^TSX), `$` for FX ($CADUSD). Pattern: ^[A-Za-z0-9.^$/:-]{1,24}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "months": 3,
  "observed_at_ms": 1798477674778,
  "source_url": "https://money.tmx.com/en/quote/SHOP/insider-activity",
  "symbol": "SHOP",
  "total_available": 219,
  "transactions": [
    {
      "amount": -1000,
      "amount_owned": 6177,
      "date": "2026-12-24",
      "filer": "Finkelstein, Harley Michael",
      "filing_date": "2026-12-24",
      "form": "sedi",
      "insider_number": "HFINKEL001",
      "insider_since": "2015-05-20",
      "market_value": -183001.5,
      "price": 183.0015,
      "price_currency": "USD",
      "registered_holder": null,
      "relationship": "Senior Officer of Issuer",
      "security": "Subordinate Voting Shares Class A Subordinate Voting Shares",
      "transaction_id": "4825066",
      "transaction_type": "Acquisition or disposition under a purchase/ownership plan",
      "transaction_type_code": 6
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_available` | Total count of insider transactions matching the requested look-back window. |
| `transactions[].filer` | Full name of the reporting insider. |
| `transactions[].relationship` | Position or role of the filer relative to the company, such as Senior Officer or Director. |
| `transactions[].insider_since` | Date the individual first registered as an insider for the issuer, formatted as YYYY-MM-DD. |
| `transactions[].date` | Date the trade took place, formatted as YYYY-MM-DD. |
| `transactions[].transaction_type` | Descriptive classification of the trade, such as an option exercise or plan acquisition. |
| `transactions[].amount` | Volume of securities traded, where positive integers denote acquisitions and negative values indicate dispositions. |
| `transactions[].amount_owned` | Total number of securities held by the insider immediately following the transaction. |
| `transactions[].price` | Execution price per security in the currency defined by price_currency. |
| `transactions[].market_value` | Total monetary value of the transaction, expressed as a negative number for dispositions and positive for acquisitions. |

### Notes

- Symbols follow TMX conventions, such as SHOP, BAM.A for share classes, and SHOP:US for dual-listed US shares.
- Results are returned in reverse chronological order; if total_available is larger than count, the response represents a truncated subset capped by limit.
- To retrieve related issuer background data or regulatory documents, use [money-tmx/company-profile](company-profile.md) and [money-tmx/filings](filings.md).
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/insider-transactions.json`](../../../catalog/models/money-tmx/insider-transactions.json) · Store page: https://www.sandbase.ai/model/money-tmx/insider-transactions
