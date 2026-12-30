# NSE India Shareholding Pattern API: pricing, parameters and code examples

`nseindia/shareholding-pattern` · data API · NSE India · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nse-india.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nseindia%2Fshareholding-pattern#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Ownership split for a known symbol; `quarters` selects how many recent quarter-ends (default 5, max 40).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fshareholding-pattern#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nseindia%2Fshareholding-pattern#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nseindia/shareholding-pattern", "symbol": "RELIANCE"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nseindia/shareholding-pattern', {'symbol': 'RELIANCE'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nseindia/shareholding-pattern", {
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
	result, err := c.Run(ctx, "nseindia/shareholding-pattern", sandbase.Params{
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

Same call via the path form: `POST /v1/api/nseindia/shareholding-pattern` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `symbol` | string | yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$.  |
| `quarters` | number |  | Number of recent quarter-ends.  |

## Details

This API returns historical quarterly shareholding breakdowns for a company listed on the National Stock Exchange of India (NSE). It provides the percentage breakdown between promoter groups, the public, and employee trusts for recent quarter-end dates. Requests require an NSE ticker symbol and optionally accept a count of recent quarters to return.

### Use cases

- Monitoring quarter-over-quarter changes in promoter stake for corporate governance tracking.
- Evaluating free float availability by tracking changes in public shareholding percentages.
- Verifying that listed entities remain compliant with statutory minimum public shareholding thresholds.
- Displaying historical ownership distribution charts on financial stock overview pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nseindia/shareholding-pattern" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "RELIANCE"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `quarters` | number | No | Number of recent quarter-ends. |
| `symbol` | string | Yes | NSE ticker symbol, e.g. RELIANCE, TCS, M&M, BAJAJ-AUTO (case-insensitive). Pattern: ^[A-Za-z0-9&\-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "country": "IN",
  "exchange": "NSE",
  "observed_at_ms": 1798474538903,
  "quarters": [
    {
      "employee_trusts_percent": null,
      "nds_id": "216074",
      "period_end": "2026-09-30",
      "promoter_group_percent": 50.44,
      "public_percent": 49.56,
      "series": "equity",
      "total_percent": 100
    }
  ],
  "source_url": "https://www.nseindia.com/get-quotes/equity?symbol=RELIANCE",
  "symbol": "RELIANCE"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of quarter-end shareholding records returned in the response. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the shareholding data was recorded. |
| `quarters[].period_end` | Closing date of the reporting quarter in YYYY-MM-DD format. |
| `quarters[].promoter_group_percent` | Percentage of total equity held by the company's promoters and promoter group. |
| `quarters[].public_percent` | Percentage of total equity held by public and non-promoter shareholders. |
| `quarters[].employee_trusts_percent` | Percentage of total equity held by employee trusts, or null if not applicable. |
| `quarters[].total_percent` | Aggregate percentage of all shareholding categories, summing to 100. |
| `quarters[].nds_id` | Filing identification number assigned by the exchange for the disclosure. |
| `symbol` | NSE trading symbol associated with the shareholding records. |

### Notes

- The `symbol` parameter is case-insensitive and accepts alphanumeric characters, hyphens, and ampersands matching the pattern `^[A-Za-z0-9&\-]+$`.
- The `quarters` parameter defaults to 5 recent quarters and accepts values up to a maximum of 40.
- For current price quotes and trading metrics for the same symbol, query [nseindia/quote](quote.md).
- To analyze earnings and balance sheet disclosures alongside equity ownership, use [nseindia/financial-results](financial-results.md).
- Data comes from NSE India and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nseindia/shareholding-pattern.json`](../../../catalog/models/nseindia/shareholding-pattern.json) · Store page: https://www.sandbase.ai/model/nseindia/shareholding-pattern
