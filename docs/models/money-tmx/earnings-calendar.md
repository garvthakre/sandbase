# TMX Money Earnings Calendar API: pricing, parameters and code examples

`money-tmx/earnings-calendar` · data API · TMX Money · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmx-money.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=money-tmx%2Fearnings-calendar#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You need which Canadian companies report earnings on a date and how they did against estimates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fearnings-calendar#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=money-tmx%2Fearnings-calendar#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "money-tmx/earnings-calendar", "date": "2026-09-23"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('money-tmx/earnings-calendar', {'date': '2026-09-23'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("money-tmx/earnings-calendar", {
  "date": "2026-09-23"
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
	result, err := c.Run(ctx, "money-tmx/earnings-calendar", sandbase.Params{
		"date": "2026-09-23",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/money-tmx/earnings-calendar` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string | yes | YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns the earnings calendar for a single date across Toronto Stock Exchange (TSX) and TSX Venture Exchange (TSXV) issuers. It provides reported and estimated earnings per share (EPS), earnings surprise values, and announcement timing. It requires a target date in YYYY-MM-DD format as input.

### Use cases

- Track which Canadian companies are scheduled to release earnings on a specific trading day.
- Identify earnings beats and misses by comparing actual EPS against consensus estimates.
- Filter morning releases from evening releases using the announcement timing field to prepare for market opens or closes.
- Monitor quarterly financial results and surprise percentages for specific TSX and TSXV tickers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/money-tmx/earnings-calendar" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date": "2026-09-23"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | Yes | YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "date": "2026-09-23",
  "items": [
    {
      "actual_eps": 0.49,
      "announce_time": "BTO",
      "eps_surprise_dollar": -0.06,
      "eps_surprise_percent": -10.9091,
      "estimated_eps": 0.55,
      "name": "AGF Management Limited Class B Non-Voting Shares",
      "source_url": "https://money.tmx.com/en/quote/AGF.B",
      "symbol": "AGF.B"
    }
  ],
  "observed_at_ms": 1798474585996,
  "source_url": "https://money.tmx.com/en/earnings"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of earnings records returned for the requested date. |
| `date` | The queried date in YYYY-MM-DD format. |
| `items[].symbol` | The stock ticker symbol of the reporting issuer. |
| `items[].name` | The full legal or corporate name of the reporting company. |
| `items[].announce_time` | Timing of the earnings release relative to market hours, such as 'BTO' (before the open) or 'AMC' (after market close), or null if unspecified. |
| `items[].actual_eps` | Reported earnings per share value in dollars, or null if not yet announced or available. |
| `items[].estimated_eps` | Consensus estimated earnings per share value in dollars, or null if no estimate exists. |
| `items[].eps_surprise_dollar` | Difference between actual and estimated earnings per share in dollars, or null when estimates are absent. |
| `items[].eps_surprise_percent` | Percentage deviation of actual EPS from estimated EPS, or null when estimates are absent. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the data was retrieved. |

### Notes

- The `date` parameter must be provided as a string matching the `YYYY-MM-DD` pattern.
- Fields representing unavailable metrics or missing estimates default to `null` instead of being omitted.
- Days without earnings announcements return a `count` of 0 and an empty `items` array.
- For associated price reactions around earnings dates, refer to [money-tmx/price-history](price-history.md) or current [money-tmx/quotes](quotes.md).
- Data comes from TMX Money and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/money-tmx/earnings-calendar.json`](../../../catalog/models/money-tmx/earnings-calendar.json) · Store page: https://www.sandbase.ai/model/money-tmx/earnings-calendar
