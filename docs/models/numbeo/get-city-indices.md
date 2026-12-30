# Numbeo Get City Indices API: pricing, parameters and code examples

`numbeo/get-city-indices` · data API · Numbeo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/numbeo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=numbeo%2Fget-city-indices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get city quality-of-life scores, safety ratings, and purchasing power indices using a city name or city ID, complete with numeric values and bands.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Fget-city-indices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Fget-city-indices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "numbeo/get-city-indices", "city": "Berlin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('numbeo/get-city-indices', {'city': 'Berlin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("numbeo/get-city-indices", {
  "city": "Berlin"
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
	result, err := c.Run(ctx, "numbeo/get-city-indices", sandbase.Params{
		"city": "Berlin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/numbeo/get-city-indices` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | Numbeo city slug: the path segment after /in/ on numbeo.com, e.g. "Berlin", "Munich", "Eberswalde-Brandenburg-Germany". Give either city or city_id, not both.  |
| `city_id` | string |  | Numbeo numeric city id as returned by search_cities (e.g. "5439" for Berlin). Resolved to the canonical page through /common/dispatcher.jsp. Give either city or city_id, not both. Pattern: ^[0-9]{1,9}$.  |

## Details

This API retrieves overall quality-of-life scores and component indices for a specific city, covering categories such as purchasing power, safety, healthcare, and cost of living. It requires either a Numbeo city slug or a numeric city identifier as an input parameter. Each index includes both a numeric value and an evaluated qualitative band.

### Use cases

- Evaluating international relocation destinations based on safety, health care, and purchasing power.
- Comparing quality-of-life metrics across multiple target cities for remote hiring packages.
- Benchmarking living conditions and local purchasing strength against baseline metropolitan areas.
- Displaying quality and safety ratings on municipal and real estate overview dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/numbeo/get-city-indices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city": "Berlin"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | No | Numbeo city slug: the path segment after /in/ on numbeo.com, e.g. "Berlin", "Munich", "Eberswalde-Brandenburg-Germany". Give either city or city_id, not both. |
| `city_id` | string | No | Numbeo numeric city id as returned by search_cities (e.g. "5439" for Berlin). Resolved to the canonical page through /common/dispatcher.jsp. Give either city or city_id, not both. Pattern: ^[0-9]{1,9}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "city": "Berlin, Germany",
  "city_id": "5439",
  "city_slug": "Berlin",
  "contributors_max": 1003,
  "contributors_min": 198,
  "indices": [
    {
      "band": "Very High",
      "name": "Purchasing Power Index",
      "url": "https://www.numbeo.com/cost-of-living/in/Berlin",
      "value": 148.88
    }
  ],
  "last_update": "26 December 2026",
  "observed_at_ms": 1798477713004,
  "quality_of_life_band": "Very High",
  "quality_of_life_index": 183,
  "url": "https://www.numbeo.com/quality-of-life/in/Berlin"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `city` | Display name of the city along with its country. |
| `quality_of_life_index` | Composite numerical score representing the overall quality of life in the city. |
| `quality_of_life_band` | Qualitative rating band for the overall quality of life, such as "Very High". |
| `indices[].name` | Title of the individual component index, such as "Purchasing Power Index" or "Safety Index". |
| `indices[].value` | Numeric rating value calculated for the component index. |
| `indices[].band` | Qualitative performance label assigned to the index score, such as "Moderate" or "High". |
| `contributors_max` | Maximum number of contributors across the data points evaluated for the city. |
| `last_update` | Date string showing when the data for this city was last modified. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the data was captured. |

### Notes

- Provide either `city` or `city_id` in the request; providing both or neither will result in an error.
- If the city slug or ID is unrecognized or has no recorded index data, the response returns a `not_found` error.
- To resolve city names or search queries into supported city IDs or slugs, use [numbeo/search-cities](search-cities.md).
- For itemized consumer prices and specific living expenses, refer to [numbeo/get-city-cost-of-living](get-city-cost-of-living.md).
- Data comes from Numbeo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/numbeo/get-city-indices.json`](../../../catalog/models/numbeo/get-city-indices.json) · Store page: https://www.sandbase.ai/model/numbeo/get-city-indices
