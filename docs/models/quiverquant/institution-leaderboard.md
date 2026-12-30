# Quiver Quantitative Institution Leaderboard API: pricing, parameters and code examples

`quiverquant/institution-leaderboard` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Finstitution-leaderboard#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find a fund's exact 13F filer name and ranking, or list top-performing institutions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Finstitution-leaderboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Finstitution-leaderboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/institution-leaderboard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/institution-leaderboard', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/institution-leaderboard", {});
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
	result, err := c.Run(ctx, "quiverquant/institution-leaderboard", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quiverquant/institution-leaderboard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of funds to return (default 50).  |
| `query` | string |  | Case-insensitive substring of the fund name.  |

## Details

This API returns a leaderboard of institutional 13F filers ranked by the estimated return of their disclosed stock portfolios. It provides metrics such as estimated AUM, holdings count, report period, and ranks for each institution. Requests take optional parameters to limit the number of returned funds or filter institutions by name.

### Use cases

- Identify the top-performing institutional investment funds based on estimated 13F portfolio returns.
- Look up a fund's exact legal 13F filer name and its current market performance rank.
- Screen for large institutions by comparing estimated stock AUM and total holdings counts.
- Monitor quarterly reporting dates across active 13F filers to track update cycles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/institution-leaderboard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of funds to return (default 50). |
| `query` | string | No | Case-insensitive substring of the fund name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "funds": [
    {
      "estimated_return_pct": 92.7487919517,
      "estimated_stock_aum_usd": 128111154,
      "fund": "SAPPHIRE VENTURES, L.P.",
      "holdings_count": 3,
      "rank": 1,
      "report_period": "2026-09-30",
      "url": "https://www.quiverquant.com/institutions/SAPPHIRE%20VENTURES%2C%20L.P./"
    }
  ],
  "matched": 8444,
  "observed_at_ms": 1798474618233,
  "query": null,
  "returned": 50,
  "source_url": "https://www.quiverquant.com/sec13f/",
  "total_funds": 8444
}
```

### Response fields

| Field | Meaning |
|---|---|
| `funds[].rank` | Performance rank of the institution among all 13F filers, starting at 1 for the highest estimated return. |
| `funds[].fund` | Official legal name of the 13F institutional filer. |
| `funds[].estimated_return_pct` | Estimated portfolio return expressed as a percentage. |
| `funds[].estimated_stock_aum_usd` | Estimated stock assets under management in US dollars based on disclosed positions. |
| `funds[].holdings_count` | Number of distinct stock positions disclosed in the filer's latest report. |
| `funds[].report_period` | End date of the 13F filing period in YYYY-MM-DD format. |
| `funds[].url` | URL to the institution's detailed portfolio and profile page on Quiver Quantitative. |
| `matched` | Total count of institutions matching the search criteria before applying the return limit. |
| `returned` | Number of fund records included in the current API response. |
| `observed_at_ms` | Timestamp when the leaderboard data was recorded, in Unix milliseconds. |

### Notes

- The `limit` parameter defines the maximum number of institutions returned and defaults to 50.
- The `query` parameter performs a case-insensitive substring search against the `fund` field.
- To look up which institutions hold shares in a specific company rather than viewing fund-level rankings, use [quiverquant/stock-institutional-holders](stock-institutional-holders.md).
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/institution-leaderboard.json`](../../../catalog/models/quiverquant/institution-leaderboard.json) · Store page: https://www.sandbase.ai/model/quiverquant/institution-leaderboard
