# FINRA bond, equity short Interest API: pricing, parameters and code examples

`finra/short-interest` · data API · FINRA bond, equity short · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finra-bond-equity-short.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finra%2Fshort-interest#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

How many shares of a ticker are sold short and how that moved over time.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fshort-interest#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fshort-interest#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finra/short-interest", "symbol": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finra/short-interest', {'symbol': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finra/short-interest", {
  "symbol": "AAPL"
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
	result, err := c.Run(ctx, "finra/short-interest", sandbase.Params{
		"symbol": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finra/short-interest` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Records per page (24 is about one year).  |
| `offset` | number |  | Offset.  |
| `symbol` | string | yes | Equity ticker, e.g. AAPL. Class shares may be written BRK.B, BRK/B or BRK-B. Pattern: ^[A-Za-z0-9][A-Za-z0-9./ -]*$.  |
| `end_date` | string |  | YYYY-MM-DD; latest settlement date to include. Default: today when start_date is given, otherwise no upper bound. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | YYYY-MM-DD; earliest settlement date to include. Default: no lower bound. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns bi-monthly FINRA consolidated short interest reports for a given exchange-listed or over-the-counter stock. It delivers historical short positions, share count changes, average daily volume, and days-to-cover metrics sorted newest first. Requests require a stock symbol, with optional parameters to filter by settlement date ranges and paginate results.

### Use cases

- Track historical changes in total shorted shares for an equity across bi-monthly settlement cycles.
- Calculate short interest ratio trends by monitoring the days-to-cover metric over time.
- Detect sudden percentage spikes or drops in short positions compared to prior reporting periods.
- Correlate bi-monthly reported short interest levels with daily trading activity from [finra/short-volume-daily](short-volume-daily.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finra/short-interest" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"symbol": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `end_date` | string | No | YYYY-MM-DD; latest settlement date to include. Default: today when start_date is given, otherwise no upper bound. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Records per page (24 is about one year). |
| `offset` | number | No | Offset. |
| `start_date` | string | No | YYYY-MM-DD; earliest settlement date to include. Default: no lower bound. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `symbol` | string | Yes | Equity ticker, e.g. AAPL. Class shares may be written BRK.B, BRK/B or BRK-B. Pattern: ^[A-Za-z0-9][A-Za-z0-9./ -]*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "end_date": null,
  "issue_name": "Apple Inc. Common Stock",
  "limit": 24,
  "market_class": "NNM",
  "next_offset": 24,
  "observed_at_ms": 1798474725024,
  "offset": 0,
  "records": [
    {
      "average_daily_volume": 36441469,
      "change": -15306431,
      "change_percent": -9.29,
      "days_to_cover": 4.1,
      "market_class": "NNM",
      "previous_short_interest": 164838306,
      "revised": null,
      "settlement_date": "2026-12-15",
      "short_interest": 149531875,
      "stock_split": null
    }
  ],
  "source": "otcMarket/consolidatedShortInterest",
  "start_date": null,
  "symbol": "AAPL",
  "total": 216,
  "url": "https://www.finra.org/finra-data/browse-catalog/equity-short-interest/data"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `symbol` | The equity ticker symbol requested, such as AAPL. |
| `issue_name` | Full company and share class description for the security. |
| `total` | The total number of bi-monthly short interest reporting records available for the symbol. |
| `next_offset` | Offset integer to supply in subsequent requests to retrieve the next page of records. |
| `records[].settlement_date` | FINRA short interest settlement date formatted as YYYY-MM-DD. |
| `records[].short_interest` | Total number of shares sold short as of the settlement date. |
| `records[].previous_short_interest` | Total number of shares sold short as of the preceding settlement report. |
| `records[].change` | Net change in shorted shares relative to the prior report. |
| `records[].change_percent` | Percentage change in short interest compared to the previous settlement report. |
| `records[].days_to_cover` | Estimated days required to close all short positions, computed as short interest divided by average daily volume. |

### Notes

- Date filters 'start_date' and 'end_date' must be formatted as YYYY-MM-DD; omitting them returns the complete available history starting from late 2017.
- Pagination is handled using 'limit' and 'offset', where 'next_offset' indicates the starting offset for the next page.
- Multi-class equity tickers can be entered using dot, slash, or hyphen separators, such as BRK.B, BRK/B, or BRK-B.
- Data comes from FINRA bond, equity short and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finra/short-interest.json`](../../../catalog/models/finra/short-interest.json) · Store page: https://www.sandbase.ai/model/finra/short-interest
