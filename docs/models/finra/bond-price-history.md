# FINRA bond, equity short Bond Price History API: pricing, parameters and code examples

`finra/bond-price-history` · data API · FINRA bond, equity short · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/finra-bond-equity-short.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=finra%2Fbond-price-history#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A dated quote series for a CUSIP or symbol: 'what did this bond trade at on each day in a range'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbond-price-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=finra%2Fbond-price-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "finra/bond-price-history", "cusip_or_symbol": "594918BB9"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('finra/bond-price-history', {'cusip_or_symbol': '594918BB9'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("finra/bond-price-history", {
  "cusip_or_symbol": "594918BB9"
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
	result, err := c.Run(ctx, "finra/bond-price-history", sandbase.Params{
		"cusip_or_symbol": "594918BB9",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/finra/bond-price-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end_date` | string |  | YYYY-MM-DD; default today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string |  | YYYY-MM-DD; default 365 days before end_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `cusip_or_symbol` | string | yes | A 9-character CUSIP (e.g. 594918BB9) or a FINRA TRACE symbol (e.g. MSFT4211185). Pattern: ^[A-Za-z0-9.]+$.  |

## Details

This API returns end-of-day TRACE price and yield figures per trading day for a single bond over a specified date range. It requires a 9-character CUSIP or a FINRA TRACE symbol as input, with optional start and end date filters. When dates are omitted, the query defaults to a 365-day period ending on the current UTC date.

### Use cases

- Plotting historical price and yield trends for a specific corporate or municipal bond.
- Benchmarking portfolio bond valuations against official end-of-day TRACE pricing.
- Analyzing historical credit spread changes relative to benchmark Treasury yields.
- Auditing past daily closing valuations for regulatory and tax reporting purposes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/finra/bond-price-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cusip_or_symbol": "594918BB9"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cusip_or_symbol` | string | Yes | A 9-character CUSIP (e.g. 594918BB9) or a FINRA TRACE symbol (e.g. MSFT4211185). Pattern: ^[A-Za-z0-9.]+$. |
| `end_date` | string | No | YYYY-MM-DD; default today (UTC). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `start_date` | string | No | YYYY-MM-DD; default 365 days before end_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cusip": "594918BB9",
  "end_date": "2026-12-28",
  "observed_at_ms": 1798474709710,
  "points": [],
  "requested": "594918BB9",
  "source": "FixedIncomeMarket/EndOfDayPriceYield",
  "start_date": "2025-12-28",
  "symbol": "MSFT4211185",
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cusip` | The 9-character CUSIP identifier for the bond. |
| `symbol` | The FINRA TRACE trading symbol associated with the bond. |
| `requested` | The exact identifier value passed into the request parameters. |
| `start_date` | The beginning date of the queried historical window in YYYY-MM-DD format. |
| `end_date` | The final date of the queried historical window in YYYY-MM-DD format. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the response data was captured. |
| `points` | A list of daily historical end-of-day price and yield data points. |
| `source` | The dataset identifier for the underlying fixed-income pricing feed. |
| `total` | The total number of daily price and yield records returned in the points array. |

### Notes

- Dates must be provided in YYYY-MM-DD format; requests return up to 5,000 trading day records per query.
- If a bond has no trading activity within the requested window, points returns as an empty array and total returns 0.
- This endpoint provides one aggregated closing quote per trading day; for individual execution records with exact execution timestamps, use [finra/bond-trades](bond-trades.md).
- Data comes from FINRA bond, equity short and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/finra/bond-price-history.json`](../../../catalog/models/finra/bond-price-history.json) · Store page: https://www.sandbase.ai/model/finra/bond-price-history
