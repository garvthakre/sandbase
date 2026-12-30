# NSE India Corporate Actions API: pricing, parameters and code examples

`nseindia/corporate-actions` · data API · NSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nseindia%2Fcorporate-actions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Dividend and action history for a known symbol; the full history NSE posts, newest first.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fcorporate-actions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fcorporate-actions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nseindia/corporate-actions", "symbol": "RELIANCE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nseindia/corporate-actions', {'symbol': 'RELIANCE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nseindia/corporate-actions", {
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
	result, err := c.Run(ctx, "nseindia/corporate-actions", sandbase.Params{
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

Same call via the path form: `POST /v1/api/nseindia/corporate-actions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$.  |

## Details

The NSE India Corporate Actions API returns historical and upcoming corporate actions for a specific equity listed on the National Stock Exchange of India. It delivers an event log covering dividends, bonus issues, stock splits, and rights offerings ordered newest first. To query the endpoint, supply an NSE ticker symbol in the request.

### Use cases

- Adjust historical share price series for stock splits and bonus distributions.
- Track cash dividend distribution histories and calculate trailing dividend yields.
- Identify upcoming ex-dates and record dates to determine shareholder eligibility for corporate benefits.
- Verify changes in nominal share face value following equity restructuring.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nseindia/corporate-actions" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "RELIANCE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `symbol` | string | Yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "actions": [
    {
      "book_closure_end": null,
      "book_closure_start": null,
      "company_name": "Reliance Industries Limited",
      "ex_date": "2026-06-05",
      "face_value": 10,
      "isin": "INE002A01018",
      "no_delivery_end": null,
      "no_delivery_start": null,
      "record_date": "2026-06-05",
      "series": "EQ",
      "subject": "Dividend - Rs 6 Per Share",
      "symbol": "RELIANCE"
    }
  ],
  "count": 28,
  "country": "IN",
  "exchange": "NSE",
  "observed_at_ms": 1798474535512,
  "source_url": "https://www.nseindia.com/api/NextApi/apiClient/GetQuoteApi?functionName=getCorpAction&symbol=RELIANCE&type=W&marketApiType=equities",
  "symbol": "RELIANCE"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `actions[].subject` | Description of the corporate action, including dividend amounts per share or bonus and split ratios. |
| `actions[].ex_date` | Date on or after which the security trades without the entitlement, in YYYY-MM-DD format. |
| `actions[].record_date` | Cut-off date set by the company to determine which shareholders qualify for the action, in YYYY-MM-DD format. |
| `actions[].face_value` | Nominal face value of the share at the time of the event. |
| `actions[].isin` | 12-character International Securities Identification Number assigned to the security. |
| `actions[].series` | Trading series code on the exchange, such as EQ for regular equity. |
| `count` | Total number of corporate action records returned for the requested symbol. |
| `observed_at_ms` | Unix timestamp in milliseconds when the corporate action record was collected. |

### Notes

- The symbol parameter is case-insensitive and accepts alphanumeric characters, ampersands, and hyphens (such as RELIANCE, M&M, or BAJAJ-AUTO).
- Results contain the full recorded history returned in a single array sorted newest first, with no page-based pagination.
- Pair this data with [nseindia/historical-prices](historical-prices.md) to compute split-adjusted price charts or [nseindia/quote](quote.md) for current trading metrics.
- Data comes from NSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nseindia/corporate-actions.json`](../../../catalog/models/nseindia/corporate-actions.json) · Store page: https://www.sandbase.ai/model/nseindia/corporate-actions
