# NSE India Financial Results API: pricing, parameters and code examples

`nseindia/financial-results` · data API · NSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nseindia%2Ffinancial-results#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Results history for a known symbol, latest quarter first.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Ffinancial-results#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Ffinancial-results#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nseindia/financial-results", "symbol": "RELIANCE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nseindia/financial-results', {'symbol': 'RELIANCE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nseindia/financial-results", {
  "symbol": "RELIANCE"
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
	result, err := c.Run(ctx, "nseindia/financial-results", sandbase.Params{
		"symbol": "RELIANCE",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nseindia/financial-results` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows to return.  |
| `period` | string |  | Result period.  |
| `symbol` | string | yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$.  |

## Details

This API returns financial result filings for an individual NSE-listed stock, ordered from newest to oldest. It covers Integrated Filing (Financials) submissions starting from March 2025 as well as historical legacy disclosures. Requests require a stock symbol and optionally accept period filters and row count limits.

### Use cases

- Retrieving links to XBRL and iXBRL financial statements for automated earnings extraction.
- Verifying whether a company filed standalone or consolidated quarterly statements.
- Checking the audit status of financial reports submitted to the exchange.
- Tracking historical financial reporting dates and submission timestamps over multiple fiscal periods.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nseindia/financial-results" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "RELIANCE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum rows to return. |
| `period` | string | No | Result period. |
| `symbol` | string | Yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "country": "IN",
  "exchange": "NSE",
  "observed_at_ms": 1798474535584,
  "period": "Quarterly",
  "results": [
    {
      "audited": "Un-Audited",
      "broadcast_date": "30-Oct-2026 21:32:55",
      "company_name": "Reliance Industries Limited",
      "consolidated": "Consolidated",
      "cumulative": null,
      "description": "Integrated Filing- Financials",
      "filing_date": "30-Oct-2026 21:32:55",
      "financial_year": "01-Apr-2026 To 31-Mar-2027",
      "format": null,
      "from_date": "2026-07-01",
      "ind_as": null,
      "industry": null,
      "is_bank": null,
      "isin": null,
      "ixbrl_url": "https://nsearchives.nseindia.in/corporate/ixbrl/INTEGRATED_FILING_INDAS_207709_30102026213255_iXBRL_WEB.html",
      "old_new_flag": null,
      "params": null,
      "pdf_url": null,
      "period": "Quarterly",
      "re_ind": null,
      "relating_to": "Second Quarter",
      "revision_remark": null,
      "seq_number": "207709",
      "source": "integrated_filing",
      "submission_type": "Original",
      "symbol": "RELIANCE",
      "to_date": "2026-09-30",
      "xbrl_url": "https://nsearchives.nseindia.in/corporate/xbrl/INTEGRATED_FILING_INDAS_1750537_30102026093254_WEB.xml"
    }
  ],
  "source_url": "https://www.nseindia.com/api/integrated-filing-results?index=equities&symbol=RELIANCE&type=Integrated+Filing-+Financials",
  "symbol": "RELIANCE"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of filing records returned in the response. |
| `period` | The reporting period filter applied to the request, such as 'Quarterly' or 'Annual'. |
| `symbol` | The NSE ticker symbol matching the queried company. |
| `results[].audited` | Audit status of the filing, typically 'Audited' or 'Un-Audited'. |
| `results[].consolidated` | Scope of the financial statement, indicating whether results are 'Consolidated' or 'Standalone'. |
| `results[].filing_date` | Timestamp when the filing was submitted to the exchange, formatted as 'DD-Mon-YYYY HH:mm:ss'. |
| `results[].financial_year` | The fiscal year range covered by the report, such as '01-Apr-2026 To 31-Mar-2027'. |
| `results[].relating_to` | Quarter or period name the report pertains to, such as 'First Quarter' or 'Second Quarter'. |
| `results[].ixbrl_url` | Direct URL to the interactive HTML iXBRL viewer for the filing on NSE archives. |
| `results[].xbrl_url` | Direct URL to download the raw XML XBRL file for the filing. |

### Notes

- The `symbol` parameter is case-insensitive and accepts standard NSE equity tickers such as 'RELIANCE' or 'BAJAJ-AUTO'.
- The `period` parameter defaults to 'Quarterly'; 'Half-Yearly' and 'Others' options only yield data for legacy listings prior to December 2024.
- The `limit` parameter sets the maximum number of results returned (default is 25).
- To find valid equity symbols or inspect current market prices around earnings releases, use [nseindia/search](search.md) and [nseindia/quote](quote.md).
- Data comes from NSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nseindia/financial-results.json`](../../../catalog/models/nseindia/financial-results.json) · Store page: https://www.sandbase.ai/model/nseindia/financial-results
