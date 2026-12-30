# CompaniesMarketCap Global Directory List Countries API: pricing, parameters and code examples

`companiesmarketcap/list-countries` · data API · CompaniesMarketCap Global Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/companiesmarketcap-global-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=companiesmarketcap%2Flist-countries#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Comparing total public equity market capitalization across countries or finding a country's ranking path for list_top_companies.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=companiesmarketcap%2Flist-countries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=companiesmarketcap%2Flist-countries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "companiesmarketcap/list-countries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('companiesmarketcap/list-countries', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("companiesmarketcap/list-countries", {});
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
	result, err := c.Run(ctx, "companiesmarketcap/list-countries", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/companiesmarketcap/list-countries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum countries to return.  |
| `query` | string |  | Optional case-insensitive substring filter on country name.  |

## Details

This API returns a ranked list of countries tracked by CompaniesMarketCap alongside aggregate equity market capitalization and listed company counts. It accepts an optional substring filter on the country name and an optional maximum limit for returned records.

### Use cases

- Compare aggregate public market capitalization across different national markets.
- Identify the ranking path of a specific country to fetch its top constituents using [companiesmarketcap/list-top-companies](list-top-companies.md).
- Analyze the total count of publicly traded companies tracked per country.
- Filter and search for specific regional markets using country name substring matching.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/companiesmarketcap/list-countries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum countries to return. |
| `query` | string | No | Optional case-insensitive substring filter on country name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "company_count": 3498,
      "name": "United States",
      "path": "/usa/largest-companies-in-the-usa-by-market-cap/",
      "rank": 1,
      "total_market_cap_display": "$79.398 T",
      "total_market_cap_usd": 79398122552516,
      "url": "https://companiesmarketcap.com/usa/largest-companies-in-the-usa-by-market-cap/"
    }
  ],
  "query": null,
  "returned": 50,
  "source_url": "https://companiesmarketcap.com/all-countries/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].name` | The standard name of the country. |
| `items[].rank` | The global ranking position of the country based on total market capitalization, starting at 1. |
| `items[].company_count` | The total number of publicly listed companies tracked in that country. |
| `items[].total_market_cap_usd` | The aggregate market capitalization of all tracked companies in the country, expressed as an integer in USD. |
| `items[].total_market_cap_display` | The aggregate market capitalization formatted as an abbreviated text string in trillions of dollars. |
| `items[].path` | The relative URL path for the country's ranking page, used as an input parameter for country-specific company endpoints. |
| `items[].url` | The fully qualified webpage URL displaying largest companies for that country. |
| `returned` | The number of country records returned in the current response. |
| `query` | The active substring filter applied to country names, or null if no query was provided. |

### Notes

- The optional `query` parameter performs a case-insensitive substring match against country names.
- Use the value in `items[].path` to supply the ranking path to the [companiesmarketcap/list-top-companies](list-top-companies.md) endpoint.
- The `limit` parameter defines the maximum number of items returned, which defaults to 50 when omitted.
- Data comes from CompaniesMarketCap Global Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/companiesmarketcap/list-countries.json`](../../../catalog/models/companiesmarketcap/list-countries.json) · Store page: https://www.sandbase.ai/model/companiesmarketcap/list-countries
