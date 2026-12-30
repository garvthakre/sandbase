# CompaniesMarketCap Global Directory List Categories API: pricing, parameters and code examples

`companiesmarketcap/list-categories` · data API · CompaniesMarketCap Global Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/companiesmarketcap-global-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=companiesmarketcap%2Flist-categories#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Comparing public market capitalization across industry sectors or finding a category path for list_top_companies.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=companiesmarketcap%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=companiesmarketcap%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "companiesmarketcap/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('companiesmarketcap/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("companiesmarketcap/list-categories", {});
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
	result, err := c.Run(ctx, "companiesmarketcap/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/companiesmarketcap/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum categories to return.  |
| `query` | string |  | Optional case-insensitive substring filter on category name.  |

## Details

This API returns tracked industry and thematic market categories along with their aggregate market capitalization, company counts, and ranking paths. It accepts an optional substring filter to search categories by name and an optional limit to restrict the number of results returned. All input parameters are optional, allowing callers to fetch the full directory by default.

### Use cases

- Compare total aggregate market capitalization across broad market sectors like Tech, AI, and Banking.
- Retrieve category path slugs to query sector-specific rankings in the list-top-companies API.
- Search for specific sector groups using case-insensitive keyword filtering.
- Analyze the distribution of tracked public companies across various industry sectors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/companiesmarketcap/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum categories to return. |
| `query` | string | No | Optional case-insensitive substring filter on category name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "company_count": 1449,
      "name": "Tech",
      "path": "/tech/largest-tech-companies-by-market-cap/",
      "rank": 1,
      "total_market_cap_display": "$51.124 T",
      "total_market_cap_usd": 51124131519557,
      "url": "https://companiesmarketcap.com/tech/largest-tech-companies-by-market-cap/"
    }
  ],
  "query": null,
  "returned": 50,
  "source_url": "https://companiesmarketcap.com/all-categories/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].name` | The common display name of the industry or sector category. |
| `items[].rank` | The ordinal ranking of the category sorted by total aggregate market capitalization, starting at 1. |
| `items[].company_count` | The total number of public companies tracked within the category. |
| `items[].total_market_cap_usd` | The aggregate market capitalization of all companies in the category, denominated in US dollars as an integer. |
| `items[].total_market_cap_display` | A human-readable string representation of the total market capitalization, formatted with currency symbol and scale abbreviation (such as 'T' for trillions). |
| `items[].path` | The canonical relative path slug representing the category directory. |
| `items[].url` | The full canonical URL for the category listing page. |
| `returned` | The total number of category items returned in the current response. |
| `query` | The search filter applied in the request, or null if no query was submitted. |

### Notes

- The `query` parameter performs a case-insensitive substring match against the category `name`.
- The `path` value can be passed into [companiesmarketcap/list-top-companies](list-top-companies.md) to fetch ranked companies within that specific category.
- When `limit` is omitted, the API defaults to returning up to 50 categories.
- Data comes from CompaniesMarketCap Global Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/companiesmarketcap/list-categories.json`](../../../catalog/models/companiesmarketcap/list-categories.json) · Store page: https://www.sandbase.ai/model/companiesmarketcap/list-categories
