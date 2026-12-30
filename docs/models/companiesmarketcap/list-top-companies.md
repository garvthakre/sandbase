# CompaniesMarketCap Global Directory List Top Companies API: pricing, parameters and code examples

`companiesmarketcap/list-top-companies` · data API · CompaniesMarketCap Global Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/companiesmarketcap-global-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=companiesmarketcap%2Flist-top-companies#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Ranking the largest public companies globally, by financial metric, or within a specific country or industry sector.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=companiesmarketcap%2Flist-top-companies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=companiesmarketcap%2Flist-top-companies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "companiesmarketcap/list-top-companies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('companiesmarketcap/list-top-companies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("companiesmarketcap/list-top-companies", {});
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
	result, err := c.Run(ctx, "companiesmarketcap/list-top-companies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/companiesmarketcap/list-top-companies` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (100 companies per page on the source).  |
| `path` | string |  | Optional country or category ranking path (e.g. '/usa/largest-companies-in-the-usa-by-market-cap/' or '/tech/largest-tech-companies-by-market-cap/').  |
| `limit` | number |  | Maximum companies to return from the page (1-100).  |
| `ranking` | string |  | Global ranking metric (ignored if 'path' is provided).  |

## Details

This endpoint returns ranked lists of public companies sorted by financial or operational metrics such as market capitalization, revenue, and employee count. It accepts optional parameters including a global ranking metric, a specific category or country ranking path, a 1-based page number, and a result limit. If no path is provided, it defaults to global rankings based on the specified metric.

### Use cases

- Displaying a leaderboard of the largest public companies ranked by market capitalization or revenue.
- Filtering top-performing companies within a specific industry sector such as technology.
- Comparing public company sizes and daily price fluctuations within a target country.
- Extracting company ticker symbols and slugs for downstream financial profile lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/companiesmarketcap/list-top-companies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum companies to return from the page (1-100). |
| `page` | number | No | 1-based page number (100 companies per page on the source). |
| `path` | string | No | Optional country or category ranking path (e.g. '/usa/largest-companies-in-the-usa-by-market-cap/' or '/tech/largest-tech-companies-by-market-cap/'). |
| `ranking` | string | No | Global ranking metric (ignored if 'path' is provided). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "change_1d_display": "0.64%",
      "country": "USA",
      "logo_url": "https://companiesmarketcap.com/img/company-logos/64/AAPL.png",
      "metric_display": "$4.991 T",
      "metric_value": 4991223332864,
      "name": "Apple",
      "price_display": "$343.46",
      "rank": 1,
      "slug": "apple",
      "symbol": "AAPL",
      "url": "https://companiesmarketcap.com/apple/marketcap/"
    }
  ],
  "page": 1,
  "ranking": "marketcap",
  "returned": 25,
  "source_url": "https://companiesmarketcap.com/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].rank` | The 1-based numerical ranking of the company within the requested list. |
| `items[].name` | The common display name of the public company. |
| `items[].symbol` | The stock ticker symbol representing the company on public exchanges. |
| `items[].country` | The country where the company is headquartered. |
| `items[].metric_value` | The unformatted numeric value of the ranking metric, such as market cap in USD. |
| `items[].change_1d_display` | The percentage change in share price over the past 24 hours or previous trading day. |
| `page` | The 1-based page number returned in the response. |
| `returned` | The total number of company records contained in the response items array. |

### Notes

- Pagination is 1-based, with the `limit` parameter controlling the number of companies returned per page up to a maximum of 100.
- Supplying the `path` parameter overrides the `ranking` parameter to filter by paths obtained from [companiesmarketcap/list-countries](list-countries.md) or [companiesmarketcap/list-categories](list-categories.md).
- Individual company records include a `slug` that can be passed to [companiesmarketcap/get-company](get-company.md) for deeper company details.
- Data comes from CompaniesMarketCap Global Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/companiesmarketcap/list-top-companies.json`](../../../catalog/models/companiesmarketcap/list-top-companies.json) · Store page: https://www.sandbase.ai/model/companiesmarketcap/list-top-companies
