# CompaniesMarketCap Global Directory Get Company API: pricing, parameters and code examples

`companiesmarketcap/get-company` · data API · CompaniesMarketCap Global Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/companiesmarketcap-global-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=companiesmarketcap%2Fget-company#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Getting detailed market cap metrics, sector tags, and multi-year market cap history for a specific public company.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=companiesmarketcap%2Fget-company#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=companiesmarketcap%2Fget-company#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "companiesmarketcap/get-company", "slug": "apple"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('companiesmarketcap/get-company', {'slug': 'apple'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("companiesmarketcap/get-company", {
  "slug": "apple"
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
	result, err := c.Run(ctx, "companiesmarketcap/get-company", sandbase.Params{
		"slug": "apple",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/companiesmarketcap/get-company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Full CompaniesMarketCap company URL (e.g. 'https://companiesmarketcap.com/apple/marketcap/').  |
| `slug` | string |  | Company slug on CompaniesMarketCap (e.g. 'apple', 'nvidia', 'microsoft', 'tsmc').  |

## Details

This API returns profile details, current valuation metrics, and historical performance data for a single public company. It accepts either the company's identifier slug or its full directory URL as an input parameter.

### Use cases

- Displaying a company's market cap, current share price, and global rank on an investment dashboard.
- Retrieving multi-year annual market cap history to chart long-term valuation trends.
- Fetching company profile assets including logos, descriptions, ticker symbols, and operating countries.
- Categorizing stocks by cross-referencing company sector tags with valuation benchmarks.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/companiesmarketcap/get-company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "apple"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | No | Company slug on CompaniesMarketCap (e.g. 'apple', 'nvidia', 'microsoft', 'tsmc'). |
| `url` | string | No | Full CompaniesMarketCap company URL (e.g. 'https://companiesmarketcap.com/apple/marketcap/'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    "Software"
  ],
  "change_1d_display": "-0.46%",
  "change_1y_display": "25.69%",
  "country": "United States",
  "description": "Apple Inc. is an American technology company based in Cupertino, California. It is best known for the iPhone. It also designs Mac computers, iPads, the Apple...",
  "history": [
    {
      "change_display": "25.1%",
      "market_cap_display": "$5.000 T",
      "year": "2026"
    }
  ],
  "logo_url": "https://companiesmarketcap.com/img/company-logos/256/AAPL.png",
  "market_cap_display": "$5.000 T",
  "name": "Apple",
  "rank": 1,
  "share_price_display": "$344.08",
  "slug": "apple",
  "source_url": "https://companiesmarketcap.com/apple/marketcap/",
  "symbol": "AAPL"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The common or corporate name of the company. |
| `symbol` | The stock ticker symbol representing the company on public exchanges. |
| `rank` | The company's current global ranking by market capitalization as an integer. |
| `share_price_display` | The current price per share formatted as a currency string. |
| `change_1d_display` | The percentage change in valuation over the last 24 hours, formatted as a signed percentage string. |
| `change_1y_display` | The percentage change in valuation over the past year, formatted as a percentage string. |
| `categories[]` | A list of sector and industry labels associated with the company. |
| `history[].year` | The four-digit calendar year for the historical market cap entry. |
| `history[].market_cap_display` | The recorded market capitalization for that year, formatted as a currency string. |

### Notes

- Requests accept either a company `slug` (such as 'apple') or a complete `url`; you do not need to provide both.
- Financial metrics such as market cap, share price, and percentage changes are returned as formatted display strings rather than raw numeric types.
- To look up company slugs and identify current market leaders, use [companiesmarketcap/list-top-companies](list-top-companies.md).
- Data comes from CompaniesMarketCap Global Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/companiesmarketcap/get-company.json`](../../../catalog/models/companiesmarketcap/get-company.json) · Store page: https://www.sandbase.ai/model/companiesmarketcap/get-company
