# QuintoAndar Brazil Real Estate Get Market Insights API: pricing, parameters and code examples

`quintoandar-com-br/get-market-insights` · data API · QuintoAndar Brazil Real Estate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quintoandar-brazil-real-estate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quintoandar-com-br%2Fget-market-insights#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Analyzing real estate price benchmarks, price distributions, and neighborhood comparisons in Brazilian cities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quintoandar-com-br%2Fget-market-insights#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quintoandar-com-br%2Fget-market-insights#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quintoandar-com-br/get-market-insights", "location": "sao-paulo-sp-brasil"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quintoandar-com-br/get-market-insights', {'location': 'sao-paulo-sp-brasil'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quintoandar-com-br/get-market-insights", {
  "location": "sao-paulo-sp-brasil"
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
	result, err := c.Run(ctx, "quintoandar-com-br/get-market-insights", sandbase.Params{
		"location": "sao-paulo-sp-brasil",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quintoandar-com-br/get-market-insights` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `mode` | string |  | Market mode: rent or sale (default rent).  |
| `location` | string | yes | QuintoAndar city or neighborhood slug (e.g. sao-paulo-sp-brasil, pinheiros-sao-paulo-sp-brasil). Street slugs have no market insights. Pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$.  |

## Details

This API retrieves QuintoAndar real estate market price statistics and neighborhood benchmarks for a specified Brazilian city or neighborhood slug. It provides aggregated metrics including average listing price, average price per square meter, distribution across price tiers, and comparative nearby or recommended areas. Requests require a valid location slug and accept an optional transaction mode for rentals or sales.

### Use cases

- Benchmarking average residential rental or sale prices across Brazilian metropolitan areas.
- Analyzing inventory distribution across specific price brackets within a city or district.
- Comparing local property valuations against adjacent or lower-cost neighboring areas.
- Evaluating property investment yields using average price per square meter statistics.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quintoandar-com-br/get-market-insights" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location": "sao-paulo-sp-brasil"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `location` | string | Yes | QuintoAndar city or neighborhood slug (e.g. sao-paulo-sp-brasil, pinheiros-sao-paulo-sp-brasil). Street slugs have no market insights. Pattern: ^[a-z0-9]+(?:-[a-z0-9]+)*$. |
| `mode` | string | No | Market mode: rent or sale (default rent). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "avg_price": 2900,
  "avg_price_per_sqm": 59.84,
  "cheapest_neighborhoods": [
    {
      "avg_price": 1000,
      "name": "Vila Boacava",
      "slug": "vila-boacava-sao-paulo-sp-brasil"
    }
  ],
  "currency": "BRL",
  "location": {
    "city": "São Paulo",
    "lat": -23.55052,
    "lng": -46.633309,
    "name": "São Paulo",
    "neighborhood": null,
    "region_type": "REGION_CITY",
    "slug": "sao-paulo-sp-brasil",
    "state": "SP",
    "street": null
  },
  "mode": "rent",
  "nearby_neighborhoods": [
    {
      "avg_price": 3672,
      "name": "Pinheiros",
      "slug": "pinheiros-sao-paulo-sp-brasil"
    }
  ],
  "price_ranges": [
    {
      "count": 433,
      "max_price": 1000
    }
  ],
  "recommended_neighborhoods": [
    {
      "avg_price": 3100,
      "count": 10738,
      "name": "Vila Mariana",
      "slug": "vila-mariana-sao-paulo-sp-brasil"
    }
  ],
  "total_listings": 74108,
  "url": "https://www.quintoandar.com.br/alugar/imovel/sao-paulo-sp-brasil"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `avg_price` | The overall average property price in the queried location, in the specified currency (typically BRL). |
| `avg_price_per_sqm` | The average price per square meter for listings in the queried location. |
| `currency` | The three-letter ISO currency code for all monetary figures, such as BRL. |
| `total_listings` | The total number of active listings available in the target market and mode. |
| `location.region_type` | The administrative region classification of the target location, such as REGION_CITY. |
| `price_ranges[].count` | The number of available listings that fall under the corresponding maximum price ceiling. |
| `price_ranges[].max_price` | The upper bound threshold for the price tier bucket. |
| `cheapest_neighborhoods[].avg_price` | The average listing price within one of the lowest-priced neighboring areas. |
| `recommended_neighborhoods[].slug` | The location slug for a recommended alternative neighborhood, usable in subsequent queries. |

### Notes

- The `location` parameter must be a valid city or neighborhood slug; street-level slugs do not return market insights.
- The `mode` parameter accepts either `rent` (default) or `sale`.
- Valid city slugs can be discovered using the [quintoandar-com-br/list-cities](list-cities.md) API, and individual properties within these regions can be retrieved via [quintoandar-com-br/search-listings](search-listings.md).
- Data comes from QuintoAndar Brazil Real Estate and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quintoandar-com-br/get-market-insights.json`](../../../catalog/models/quintoandar-com-br/get-market-insights.json) · Store page: https://www.sandbase.ai/model/quintoandar-com-br/get-market-insights
