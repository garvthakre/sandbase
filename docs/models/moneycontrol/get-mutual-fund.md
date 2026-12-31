# Moneycontrol Mutual Fund Details API: pricing, parameters and code examples

`moneycontrol/get-mutual-fund` · data API · Moneycontrol · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/moneycontrol.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=moneycontrol%2Fget-mutual-fund#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

NAV, returns, costs and portfolio of one mutual fund scheme.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=moneycontrol%2Fget-mutual-fund#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=moneycontrol%2Fget-mutual-fund#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "moneycontrol/get-mutual-fund", "isin": "INF879O01027"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('moneycontrol/get-mutual-fund', {'isin': 'INF879O01027'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("moneycontrol/get-mutual-fund", {
  "isin": "INF879O01027"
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
	result, err := c.Run(ctx, "moneycontrol/get-mutual-fund", sandbase.Params{
		"isin": "INF879O01027",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/moneycontrol/get-mutual-fund` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `isin` | string | yes | Scheme ISIN, e.g. `INF879O01027` (Parag Parikh Flexi Cap Direct Growth); `search` with kind `mutual_fund` finds it.  |
| `max_holdings` | number |  | Top holdings to return; 0 skips the portfolio call.  |

## Details

Returns detailed metrics for an Indian mutual fund scheme identified by its ISIN, including NAV, AUM, expense ratio, and CAGR performance. It also provides portfolio breakdowns such as asset allocation, market-cap distributions, risk ratios, and top holdings. The request requires a valid scheme ISIN and accepts an optional limit for the number of holdings returned.

### Use cases

- Displaying up-to-date NAV, expense ratios, and AUM on fund research pages.
- Auditing mutual fund risk metrics like Sharpe ratio, beta, and portfolio turnover.
- Analyzing asset allocation and equity market-cap splits across investment portfolios.
- Inspecting top holding weights and fund manager tenures for investment due diligence.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/moneycontrol/get-mutual-fund" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"isin": "INF879O01027"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `isin` | string | Yes | Scheme ISIN, e.g. `INF879O01027` (Parag Parikh Flexi Cap Direct Growth); `search` with kind `mutual_fund` finds it. |
| `max_holdings` | number | No | Top holdings to return; 0 skips the portfolio call. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active": true,
  "amc": "PPFAS Asset Management Pvt. Ltd",
  "asset_allocation_percent": {
    "cash": 5.77,
    "debt": 0.29,
    "equity": 93.94,
    "other": 0
  },
  "aum_cr": 161562.09,
  "benchmark": "Nifty 500 TR INR",
  "category": "Equity",
  "expense_ratio_percent": 0.68,
  "fund_managers": [
    {
      "name": "Rajeev Thakkar",
      "role": "Manager",
      "start_date": "24 May, 2013"
    }
  ],
  "holdings_count": 127,
  "imid": "MPP002",
  "investment_style": "Large Blend",
  "is_etf": false,
  "isin": "INF879O01027",
  "launch_date": "24 May, 2013",
  "market_cap_split_percent": {
    "large_cap": 71.06,
    "mid_cap": 8.1,
    "other": 18.08,
    "small_cap": 2.76
  },
  "name": "Parag Parikh Flexi Cap Direct Growth",
  "nav": 95.64,
  "nav_change": -0.68,
  "nav_change_percent": -0.71,
  "nav_date": "24 Dec, 2026",
  "objective": "To seek to generate long-term capital growth from an actively managed portfolio primarily of Equity and Equity Related Securities. Scheme shall invest in Ind...",
  "observed_at_ms": 1798474614970,
  "option": "Growth",
  "plan": "Direct",
  "rating": 5,
  "returns_cagr_percent": {
    "10y": 18.01,
    "3y": 11.17,
    "5y": 12.35,
    "7y": 19.35,
    "since_inception": 18.08
  },
  "risk": {
    "beta_3y": 0.62,
    "riskometer": "Very High Risk",
    "sharpe_ratio": 0.67,
    "standard_deviation": 10.75,
    "turnover_ratio": 22.93
  },
  "short_name": "Parag Parikh Flexi Cap Dir Gr",
  "source_url": "https://www.moneycontrol.com/mutual-funds/nav/parag-parikh-flexi-cap-fund-direct-plan/MPP002",
  "sub_category": "Flexi Cap",
  "top_holdings": [
    {
      "name": "HDFC Bank Ltd",
      "sector": null,
      "value_inr": 138776961000,
      "weight_percent": 8.59
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `isin` | Unique 12-character International Securities Identification Number for the scheme. |
| `nav` | Latest reported Net Asset Value per unit in Indian Rupees. |
| `aum_cr` | Total Assets Under Management for the scheme expressed in Crores INR. |
| `expense_ratio_percent` | Annual recurring management and operational expenses charged by the scheme as a percentage. |
| `returns_cagr_percent` | Compounded Annual Growth Rate percentage returns across multiple time horizons and since inception. |
| `risk.riskometer` | Standard regulatory risk label assigned to the fund, such as Very High Risk. |
| `market_cap_split_percent` | Percentage breakdown of the equity portfolio allocated to large-cap, mid-cap, small-cap, and other categories. |
| `fund_managers[].name` | Full name of an active fund manager assigned to the scheme. |
| `top_holdings[].weight_percent` | Portfolio allocation of the specific holding represented as a percentage of total assets. |

### Notes

- If you do not know the scheme's ISIN, you can find it by querying [moneycontrol/search](search.md) with the `mutual_fund` kind.
- The optional `max_holdings` parameter controls how many portfolio assets are returned; setting it to 0 omits the portfolio data call.
- Monetary asset values in `top_holdings[].value_inr` are reported as raw integer amounts in INR, whereas overall fund AUM is represented in Crores via `aum_cr`.
- Data comes from Moneycontrol and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/moneycontrol/get-mutual-fund.json`](../../../catalog/models/moneycontrol/get-mutual-fund.json) · Store page: https://www.sandbase.ai/model/moneycontrol/get-mutual-fund
