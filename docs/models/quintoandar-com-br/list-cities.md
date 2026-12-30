# QuintoAndar Brazil Real Estate List Cities API: pricing, parameters and code examples

`quintoandar-com-br/list-cities` · data API · QuintoAndar Brazil Real Estate · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/quintoandar-brazil-real-estate.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=quintoandar-com-br%2Flist-cities#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Discovering valid QuintoAndar city slugs before searching rental/sale listings or pulling market insights.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=quintoandar-com-br%2Flist-cities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=quintoandar-com-br%2Flist-cities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "quintoandar-com-br/list-cities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('quintoandar-com-br/list-cities', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("quintoandar-com-br/list-cities", {});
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
	result, err := c.Run(ctx, "quintoandar-com-br/list-cities", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/quintoandar-com-br/list-cities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `mode` | string |  | Optional filter to cities supporting rent or sale search.  |
| `limit` | number |  | Maximum cities to return (default 50).  |
| `query` | string |  | Optional substring filter on city name, state name, or slug.  |
| `state` | string |  | Optional 2-letter Brazilian state code (e.g. SP, RJ, MG). Pattern: ^[A-Za-z]{2}$.  |

## Details

Returns the list of Brazilian cities covered by QuintoAndar, including city identifiers, search slugs, state codes, and support for rental or sale listings. It accepts optional filters for text search, two-letter state codes, transaction modes, and result limits. Cities or states omitted from this list do not have active coverage on the platform.

### Use cases

- Look up city search slugs before querying listing search endpoints.
- Verify whether QuintoAndar has active coverage in a specific Brazilian city or state.
- Filter for cities that support rental transactions versus property sales.
- Map QuintoAndar internal region IDs and hash IDs to standardized Brazilian municipalities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/quintoandar-com-br/list-cities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum cities to return (default 50). |
| `mode` | string | No | Optional filter to cities supporting rent or sale search. |
| `query` | string | No | Optional substring filter on city name, state name, or slug. |
| `state` | string | No | Optional 2-letter Brazilian state code (e.g. SP, RJ, MG). Pattern: ^[A-Za-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cities": [
    {
      "hash_id": "41d49u4ekw",
      "name": "São Paulo",
      "primary_market_enabled": true,
      "region_id": 39,
      "rent_enabled": true,
      "rent_url": "https://www.quintoandar.com.br/alugar/imovel/sao-paulo-sp-brasil",
      "sale_enabled": true,
      "sale_url": "https://www.quintoandar.com.br/comprar/imovel/sao-paulo-sp-brasil",
      "slug": "sao-paulo-sp-brasil",
      "state": "SP",
      "state_name": "São Paulo"
    }
  ],
  "matched": 87,
  "returned": 50,
  "total": 87,
  "url": "https://www.quintoandar.com.br/alugar/imovel/sao-paulo-sp-brasil"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cities[]` | List of cities matching the request filters where QuintoAndar operates. |
| `cities[].hash_id` | Unique alphanumeric identifier string for the city. |
| `cities[].name` | Official name of the city. |
| `cities[].region_id` | Numeric internal regional identifier assigned by QuintoAndar. |
| `cities[].rent_enabled` | Boolean indicating whether rental listings are available in this city. |
| `cities[].sale_enabled` | Boolean indicating whether sale listings are available in this city. |
| `cities[].slug` | URL-friendly string used to target this city in search and data endpoints. |
| `cities[].state` | Two-letter abbreviation of the Brazilian state (e.g., SP, RJ, MG). |
| `matched` | Total count of cities that match the specified filters. |
| `returned` | Number of city records returned in the current response, bounded by limit. |

### Notes

- State filters must be provided as 2-letter uppercase or lowercase Brazilian state abbreviations (e.g., 'SP').
- Results default to a maximum of 50 cities unless adjusted using the 'limit' parameter.
- Slugs extracted from 'cities[].slug' can be passed directly to [quintoandar-com-br/search-listings](search-listings.md) and [quintoandar-com-br/get-market-insights](get-market-insights.md).
- Data comes from QuintoAndar Brazil Real Estate and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/quintoandar-com-br/list-cities.json`](../../../catalog/models/quintoandar-com-br/list-cities.json) · Store page: https://www.sandbase.ai/model/quintoandar-com-br/list-cities
