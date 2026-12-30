# Quiver Quantitative Stock Exec Compensation API: pricing, parameters and code examples

`quiverquant/stock-exec-compensation` · data API · Quiver Quantitative · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quiver-quantitative.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quiverquant%2Fstock-exec-compensation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

How much a company's executives were paid.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-exec-compensation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quiverquant%2Fstock-exec-compensation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quiverquant/stock-exec-compensation", "ticker": "AAPL"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quiverquant/stock-exec-compensation', {'ticker': 'AAPL'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quiverquant/stock-exec-compensation", {
  "ticker": "AAPL"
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
	result, err := c.Run(ctx, "quiverquant/stock-exec-compensation", sandbase.Params{
		"ticker": "AAPL",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quiverquant/stock-exec-compensation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ticker` | string | yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$.  |

## Details

This API returns executive compensation details for a company's named officers from its most recent proxy filing. It reports cash salaries, bonuses, stock and option grants, total pay, and year-over-year change rates. Requests require a single stock ticker symbol.

### Use cases

- Compare base salary versus equity awards for senior officers at a specific company.
- Track year-over-year percentage changes in executive pay for corporate governance reviews.
- Audit executive compensation packages against reported corporate performance metrics.
- Identify the highest-earning officers and their specific roles within an organization.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quiverquant/stock-exec-compensation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ticker": "AAPL"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `ticker` | string | Yes | Ticker as Quiver spells it (NVDA, BRK.B). Case-insensitive. Pattern: ^[A-Za-z0-9.\-]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": "USD",
  "executive_count": 6,
  "executives": [
    {
      "bonus_change": 0,
      "bonus_usd": 12000000,
      "name": "Tim Cook",
      "role": "CEO",
      "salary_change": 0,
      "salary_usd": 3000000,
      "stock_and_option_awards_change": -0.009531124906277388,
      "stock_and_option_awards_usd": 57535293,
      "total_compensation_change": -0.004221844738309333,
      "total_compensation_usd": 74294811
    }
  ],
  "fiscal_year": "2025",
  "observed_at_ms": 1798474619988,
  "source_url": "https://www.quiverquant.com/stock/AAPL/",
  "ticker": "AAPL"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `fiscal_year` | The fiscal year covered by the proxy disclosure, formatted as a string. |
| `executive_count` | The total number of named executive officers returned in the report. |
| `executives[].name` | Full name of the executive officer. |
| `executives[].role` | Official job title or role held by the officer at the company. |
| `executives[].salary_usd` | Base salary paid to the officer during the fiscal year, in US dollars. |
| `executives[].bonus_usd` | Cash bonus compensation paid to the officer, in US dollars. |
| `executives[].stock_and_option_awards_usd` | Grant-date fair value of stock and option awards granted during the year, in US dollars. |
| `executives[].total_compensation_usd` | Total compensation package value for the officer, in US dollars. |
| `executives[].total_compensation_change` | Year-over-year fractional change in total compensation (for example, -0.0042 represents a decrease of approximately 0.42%). |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the data was retrieved or updated. |

### Notes

- The ticker parameter is case-insensitive and accepts 1 to 12 alphanumeric characters, dots, and hyphens (e.g., AAPL or BRK.B).
- Change fields such as `total_compensation_change` and `stock_and_option_awards_change` are expressed as decimal ratios rather than percentage integers.
- You can cross-reference executive transactions with [quiverquant/stock-insider-trades](stock-insider-trades.md) to compare equity awards with executive market sales.
- Data comes from Quiver Quantitative and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quiverquant/stock-exec-compensation.json`](../../../catalog/models/quiverquant/stock-exec-compensation.json) · Store page: https://www.sandbase.ai/model/quiverquant/stock-exec-compensation
