# Numbeo Search Cities API: pricing, parameters and code examples

`numbeo/search-cities` · data API · Numbeo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/numbeo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=numbeo%2Fsearch-cities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First step when you only know a city name: resolve it to a city_id, then pass city_id to get_city_indices, get_city_cost_of_living or use the label's city and country in compare_cities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Fsearch-cities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Fsearch-cities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "numbeo/search-cities", "query": "Berlin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('numbeo/search-cities', {'query': 'Berlin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("numbeo/search-cities", {
  "query": "Berlin"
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
	result, err := c.Run(ctx, "numbeo/search-cities", sandbase.Params{
		"query": "Berlin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/numbeo/search-cities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | City name or prefix, at least 1 character (e.g. "Berlin", "Ham").  |

## Details

This API searches for Numbeo city records matching a name prefix and returns city identifiers, names, and country labels. It requires a single `query` parameter containing at least one character. The returned `city_id` values serve as required inputs for downstream city-level endpoints.

### Use cases

- Resolving a city name into a Numbeo city_id before fetching cost of living or quality of life data.
- Powering autocomplete search fields in travel planning or relocation applications.
- Disambiguating cities that share the same name across different countries.
- Standardizing free-form user city inputs into normalized 'City, Country' strings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/numbeo/search-cities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Berlin"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | City name or prefix, at least 1 character (e.g. "Berlin", "Ham"). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "observed_at_ms": 1798474714459,
  "query": "Berlin",
  "results": [
    {
      "city": "Berlin",
      "city_id": "5439",
      "country": "Germany",
      "label": "Berlin, Germany",
      "url": "https://www.numbeo.com/common/dispatcher.jsp?where=https%3A%2F%2Fwww.numbeo.com%2Fcost-of-living%2Fin%2F&city_id=5439"
    }
  ],
  "source_url": "https://www.numbeo.com/common/CitySearchJson?term=Berlin"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of city matches returned in the results array. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the query was executed. |
| `query` | The search string submitted in the request. |
| `results[].city` | Name of the matched city. |
| `results[].city_id` | Unique numeric identifier for the city, returned as a string. |
| `results[].country` | Name of the country where the matched city is located. |
| `results[].label` | Formatted display string showing the city and country separated by a comma. |
| `results[].url` | Web address pointing to the Numbeo cost-of-living page for the city. |
| `source_url` | Upstream search URL used to generate the city match data. |

### Notes

- The `query` parameter must contain at least one character.
- An empty `results` array represents a valid search with no matches, not an error.
- Use the returned `city_id` to query endpoints like [numbeo/get-city-cost-of-living](get-city-cost-of-living.md) and [numbeo/get-city-indices](get-city-indices.md).
- Data comes from Numbeo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/numbeo/search-cities.json`](../../../catalog/models/numbeo/search-cities.json) · Store page: https://www.sandbase.ai/model/numbeo/search-cities
