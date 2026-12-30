# FINRA bond, equity short Bond Trades API: pricing, parameters and code examples

`finra/bond-trades` · data API · FINRA bond, equity short · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finra-bond-equity-short.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finra%2Fbond-trades#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Trade-level history for a symbol or CUSIP.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbond-trades#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbond-trades#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finra/bond-trades", "symbol": "AAPL4880748"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finra/bond-trades', {'symbol': 'AAPL4880748'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finra/bond-trades", {
  "symbol": "AAPL4880748"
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
	result, err := c.Run(ctx, "finra/bond-trades", sandbase.Params{
		"symbol": "AAPL4880748",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finra/bond-trades` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cusip` | string |  | 9-character CUSIP; resolved to its TRACE symbol through the securities master first. Pattern: ^[A-Za-z0-9]{9}$.  |
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `symbol` | string |  | FINRA TRACE symbol (e.g. AAPL4880748). Pattern: ^[A-Za-z0-9.]+$.  |
| `end_date` | string |  | YYYY-MM-DD; default today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | YYYY-MM-DD; default 7 days before end_date. FINRA serves roughly one year of intraday history. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This endpoint returns individual TRACE secondary market trade records for a corporate or agency bond, sorted with the most recent executions first. Queries require an identifier—either a TRACE symbol or a 9-character CUSIP—along with optional start and end dates. Each trade record includes execution timestamp, volume, price, yield, reporting side, and regulatory modifiers.

### Use cases

- Auditing best execution by verifying execution timestamps, prices, and counterparty classifications against benchmark data.
- Analyzing intraday liquidity and spread behavior for a specific bond over recent trading sessions.
- Measuring institutional versus retail trade activity by tracking transaction quantities and dealer-to-customer trades.
- Calculating volume-weighted average prices (VWAP) over custom intraday or multi-day intervals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finra/bond-trades" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "AAPL4880748"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cusip` | string | No | 9-character CUSIP; resolved to its TRACE symbol through the securities master first. Pattern: ^[A-Za-z0-9]{9}$. |
| `end_date` | string | No | YYYY-MM-DD; default today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `start_date` | string | No | YYYY-MM-DD; default 7 days before end_date. FINRA serves roughly one year of intraday history. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `symbol` | string | No | FINRA TRACE symbol (e.g. AAPL4880748). Pattern: ^[A-Za-z0-9.]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cusip": "037833DQ0",
  "end_date": "2026-12-28",
  "issuer_name": "APPLE INC",
  "limit": 50,
  "next_offset": null,
  "observed_at_ms": 1798477691364,
  "offset": 0,
  "source": "FixedIncomeMarket/CorporateAndAgencyTradeHistory",
  "start_date": "2026-12-21",
  "symbol": "AAPL4880748",
  "total": 25,
  "trades": [
    {
      "as_of": null,
      "ats": null,
      "contra_party_type": "C",
      "execution_date": "2026-12-24",
      "execution_time": "11:25:38",
      "modifier": null,
      "modifier2": null,
      "price": 60.916,
      "quantity": 2000,
      "quantity_capped": false,
      "remuneration": "C",
      "reporting_party_type": "D",
      "side": "B",
      "special_price": null,
      "status": "M",
      "yield": 6.172919
    }
  ],
  "url": "https://www.finra.org/finra-data/fixed-income/trade-history?symbol=AAPL4880748&bondType=CA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `trades[].execution_date` | Date the transaction occurred, formatted as YYYY-MM-DD. |
| `trades[].execution_time` | Time the transaction was executed, formatted as HH:MM:SS. |
| `trades[].price` | Executed bond price expressed as a percentage of par value. |
| `trades[].quantity` | Total face value quantity of bonds transacted. |
| `trades[].yield` | Calculated annual yield for the trade execution, expressed as a percentage. |
| `trades[].side` | Capacity of the reporting party in the trade, where 'B' denotes a buy and 'S' denotes a sell. |
| `trades[].contra_party_type` | Counterparty type code, such as 'D' for dealer or 'C' for customer. |
| `trades[].ats` | Flag indicating if the execution occurred on an Alternative Trading System ('Y' or null). |
| `total` | Total count of trade records returned for the specified query and date range. |

### Notes

- Input either a TRACE `symbol` or a 9-character `cusip`; if provided, the CUSIP is resolved to its TRACE symbol prior to execution.
- Dates must follow `YYYY-MM-DD` format; when omitted, `end_date` defaults to today (UTC) and `start_date` defaults to 7 days prior, with roughly one year of history available.
- Pagination is controlled using `limit` and `offset`; `next_offset` provides the value for retrieving the next page of records, returning null on the final page.
- For summary pricing data or finding symbols, see [finra/bond-search](bond-search.md) and [finra/bond-price-history](bond-price-history.md).
- Data comes from FINRA bond, equity short and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finra/bond-trades.json`](../../../catalog/models/finra/bond-trades.json) · Store page: https://www.sandbase.ai/model/finra/bond-trades
