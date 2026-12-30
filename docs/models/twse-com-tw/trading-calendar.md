# Taiwan Stock Exchange Trading Calendar API: pricing, parameters and code examples

`twse-com-tw/trading-calendar` · data API · Taiwan Stock Exchange · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/taiwan-stock-exchange.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=twse-com-tw%2Ftrading-calendar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check whether a date is a TWSE trading day for the published year.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Ftrading-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=twse-com-tw%2Ftrading-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "twse-com-tw/trading-calendar"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('twse-com-tw/trading-calendar', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("twse-com-tw/trading-calendar", {});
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
	result, err := c.Run(ctx, "twse-com-tw/trading-calendar", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/twse-com-tw/trading-calendar` with the body above minus `model`.

## Details

This API returns the Taiwan Stock Exchange (TWSE) holiday and special-session trading calendar for the currently published year. It takes no request parameters and always returns the official schedule as posted by the exchange. The response includes dates, holiday names, and operational notes such as settlement-only dates.

### Use cases

- Determine whether the TWSE is open for active trading on a given date.
- Identify pre-holiday settlement-only dates when the market is closed to trading but processing transactions.
- Schedule automated data collection jobs around known exchange market holidays.
- Prevent trading algorithms from attempting order placement on market closures.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/twse-com-tw/trading-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 29,
  "days": [
    {
      "date": "2027-01-01",
      "description": "依規定放假1日。",
      "name": "中華民國開國紀念日"
    }
  ],
  "exchange": "TWSE",
  "observed_at_ms": 1798474894726,
  "source_url": "https://www.twse.com.tw/rwd/zh/holidaySchedule/holidaySchedule?response=json",
  "year": 2027
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of special schedule events and holidays listed for the year. |
| `days[]` | An array containing individual calendar events, holidays, and non-trading days. |
| `days[].date` | The date of the scheduled event in ISO 8601 YYYY-MM-DD format. |
| `days[].name` | The name of the holiday or special session event in Traditional Chinese. |
| `days[].description` | Detailed trading and settlement instructions for the date in Traditional Chinese. |
| `exchange` | The stock exchange identifier, formatted as a string (TWSE). |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the calendar data was retrieved. |
| `source_url` | The official TWSE URL where the source holiday schedule is published. |
| `year` | The four-digit calendar year covered by the schedule. |

### Notes

- The API accepts no query parameters and always returns data exclusively for the single year currently published by the exchange.
- Holiday titles and operational notes are returned in Traditional Chinese as issued by the TWSE.
- Use this endpoint alongside [twse-com-tw/daily-prices](daily-prices.md) to verify whether missing price points align with expected exchange closures.
- Data comes from Taiwan Stock Exchange and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/twse-com-tw/trading-calendar.json`](../../../catalog/models/twse-com-tw/trading-calendar.json) · Store page: https://www.sandbase.ai/model/twse-com-tw/trading-calendar
