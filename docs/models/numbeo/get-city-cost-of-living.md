# Numbeo Get City Cost of Living API: pricing, parameters and code examples

`numbeo/get-city-cost-of-living` · data API · Numbeo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/numbeo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=numbeo%2Fget-city-cost-of-living#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Per-item prices, rent and salary for a city, optionally converted to a currency of your choice.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Fget-city-cost-of-living#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Fget-city-cost-of-living#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "numbeo/get-city-cost-of-living", "city": "Berlin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('numbeo/get-city-cost-of-living', {'city': 'Berlin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("numbeo/get-city-cost-of-living", {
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
	result, err := c.Run(ctx, "numbeo/get-city-cost-of-living", sandbase.Params{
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

Same call via the path form: `POST /v1/api/numbeo/get-city-cost-of-living` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string |  | Numbeo city slug: the path segment after /in/ on numbeo.com, e.g. "Berlin", "Munich", "Eberswalde-Brandenburg-Germany". Give either city or city_id, not both.  |
| `city_id` | string |  | Numbeo numeric city id as returned by search_cities (e.g. "5439" for Berlin). Resolved to the canonical page through /common/dispatcher.jsp. Give either city or city_id, not both. Pattern: ^[0-9]{1,9}$.  |
| `display_currency` | string |  | ISO 4217 code for displayCurrency (e.g. "USD", "EUR"). Default: the city's or country's local currency as Numbeo renders it. Pattern: ^[A-Z]{3}$.  |

## Details

This API returns detailed cost-of-living data for a specified city, including estimated monthly living expenses for individuals and families, itemized consumer prices across multiple categories, and nearby comparative cities. Requests require either a city slug or a numeric city ID, with an optional currency code to convert reported prices.

### Use cases

- Calculate estimated relocation expenses and living budgets for employees moving to a new city.
- Display local item prices such as restaurant meals, groceries, and transportation for travel and destination guides.
- Compare rental costs and property purchase prices across target cities in real estate analysis platforms.
- Benchmark city-specific compensation packages against local median monthly net salaries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/numbeo/get-city-cost-of-living" \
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
| `display_currency` | string | No | ISO 4217 code for displayCurrency (e.g. "USD", "EUR"). Default: the city's or country's local currency as Numbeo renders it. Pattern: ^[A-Z]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "city": "Berlin",
  "city_id": "5439",
  "city_slug": "Berlin",
  "contributors": 285,
  "country": "Germany",
  "currency": "EUR",
  "entries_last_12_months": 2426,
  "last_update": "28 December 2026",
  "nearby_cities": [
    {
      "city_slug": "Eberswalde-Brandenburg-Germany",
      "distance_text": "35.26 miles",
      "name": "Eberswalde, Brandenburg",
      "url": "https://www.numbeo.com/cost-of-living/in/Eberswalde-Brandenburg-Germany"
    }
  ],
  "observed_at_ms": 1798477710158,
  "prices": [
    {
      "category": "Restaurants",
      "item": "Meal at an Inexpensive Restaurant",
      "price": 15,
      "price_text": "€15.00",
      "range_high": 28,
      "range_low": 10
    }
  ],
  "summary": {
    "family_of_four_monthly_text": "$3,818.9 (€3,569.8)",
    "sentences": [
      "The estimated monthly costs for a family of four are $3,818.9 (€3,569.8), excluding rent (using our estimator)."
    ],
    "single_person_monthly_text": "$1,111.7 (€1,039.2)"
  },
  "url": "https://www.numbeo.com/cost-of-living/in/Berlin"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currency` | Three-letter ISO 4217 code representing the currency used for all values in the prices array. |
| `contributors` | Total count of distinct contributors who have submitted pricing data for the city. |
| `last_update` | Date when the city's cost-of-living figures were most recently updated, expressed as a formatted string. |
| `summary.family_of_four_monthly_text` | Estimated monthly living costs for a family of four excluding rent, formatted as text in USD and local currency. |
| `summary.single_person_monthly_text` | Estimated monthly living costs for a single person excluding rent, formatted as text in USD and local currency. |
| `prices[].category` | Broad expense category for the item, such as Restaurants, Markets, or Utilities. |
| `prices[].item` | Name and specific description of the tracked product or service. |
| `prices[].price` | Average reported numeric price of the item denominated in the reported currency. |
| `prices[].range_low` | Lower bound of the typical reported price range for the item. |
| `nearby_cities[].distance_text` | Distance between the target city and the nearby city, formatted as a string including units in miles. |

### Notes

- You must supply either city or city_id in the request, but not both at the same time.
- Numeric city identifiers can be discovered by calling [numbeo/search-cities](search-cities.md).
- Use display_currency with a 3-letter uppercase ISO 4217 code (e.g., "USD" or "EUR") to convert returned prices from the local default currency.
- Data comes from Numbeo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/numbeo/get-city-cost-of-living.json`](../../../catalog/models/numbeo/get-city-cost-of-living.json) · Store page: https://www.sandbase.ai/model/numbeo/get-city-cost-of-living
