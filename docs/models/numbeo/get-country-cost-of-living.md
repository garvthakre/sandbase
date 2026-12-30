# Numbeo Get Country Cost of Living API: pricing, parameters and code examples

`numbeo/get-country-cost-of-living` · data API · Numbeo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/numbeo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=numbeo%2Fget-country-cost-of-living#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

National-level prices and the list of a country's cities Numbeo ranks (each with its city_slug for the detail functions).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Fget-country-cost-of-living#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=numbeo%2Fget-country-cost-of-living#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "numbeo/get-country-cost-of-living", "country": "Germany"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('numbeo/get-country-cost-of-living', {'country': 'Germany'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("numbeo/get-country-cost-of-living", {
  "country": "Germany"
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
	result, err := c.Run(ctx, "numbeo/get-country-cost-of-living", sandbase.Params{
		"country": "Germany",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/numbeo/get-country-cost-of-living` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `country` | string | yes | English country name as Numbeo prints it, e.g. "Germany", "United States" (the `country` part of a search_cities label).  |
| `display_currency` | string |  | ISO 4217 code for displayCurrency (e.g. "USD", "EUR"). Default: the city's or country's local currency as Numbeo renders it. Pattern: ^[A-Z]{3}$.  |

## Details

This endpoint returns aggregated national cost of living data for a specified country, including average consumer prices, city rankings with index scores, and list of regional administrative units. It requires an English country name and optionally accepts a three-letter currency code to standardize displayed prices.

### Use cases

- Benchmark national average prices across categories like restaurants, groceries, and housing.
- List and rank a country's cities by their overall cost of living and purchasing power indices.
- Extract city slugs needed to query city-specific cost of living endpoints.
- Convert national price tables and price ranges into a preferred display currency.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/numbeo/get-country-cost-of-living" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "Germany"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | Yes | English country name as Numbeo prints it, e.g. "Germany", "United States" (the `country` part of a search_cities label). |
| `display_currency` | string | No | ISO 4217 code for displayCurrency (e.g. "USD", "EUR"). Default: the city's or country's local currency as Numbeo renders it. Pattern: ^[A-Z]{3}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "admin_units": [
    {
      "name": "Baden-Württemberg",
      "url": "https://www.numbeo.com/cost-of-living/admin1Unit?country=Germany&unit=Baden-W%C3%BCrttemberg"
    }
  ],
  "cities": [
    {
      "city": "Munich",
      "city_slug": "Munich",
      "cost_of_living_index": 72.7,
      "cost_of_living_plus_rent_index": 55.2,
      "groceries_index": 68.7,
      "local_purchasing_power_index": 155.7,
      "rank": 1,
      "rent_index": 36.3,
      "restaurant_price_index": 67.6,
      "url": "https://www.numbeo.com/cost-of-living/in/Munich"
    }
  ],
  "contributors": 1297,
  "country": "Germany",
  "currency": "EUR",
  "entries_last_12_months": 31753,
  "last_update": "28 December 2026",
  "observed_at_ms": 1798474710903,
  "prices": [
    {
      "category": "Restaurants",
      "item": "Meal at an Inexpensive Restaurant",
      "price": 15,
      "price_text": "€15.00",
      "range_high": 25,
      "range_low": 9
    }
  ],
  "url": "https://www.numbeo.com/cost-of-living/country_result.jsp?country=Germany"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | The English name of the requested country. |
| `currency` | ISO 4217 code for the currency used in the price fields. |
| `prices[].category` | The spending category for the item, such as Restaurants or Groceries. |
| `prices[].item` | The name of the measured good or service. |
| `prices[].price` | National average price of the item expressed in the active currency. |
| `prices[].range_low` | Lower bound of typical reported prices for the item. |
| `prices[].range_high` | Upper bound of typical reported prices for the item. |
| `cities[].city_slug` | The identifier for the city, used as an input parameter in city-level endpoints. |
| `cities[].cost_of_living_index` | Relative price index for consumer goods and services compared to New York City (base 100). |
| `admin_units[].name` | Name of a first-level administrative subdivision with cost of living data. |

### Notes

- Country names must match standard English naming; valid names can be retrieved via [numbeo/search-cities](search-cities.md).
- Use values from `cities[].city_slug` to query detailed city breakdowns via [numbeo/get-city-cost-of-living](get-city-cost-of-living.md).
- Prices default to the local national currency unless overridden with a 3-letter uppercase ISO 4217 code in `display_currency`.
- If the country name is unrecognised or has no recorded data, the service returns a `not_found` error.
- Data comes from Numbeo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/numbeo/get-country-cost-of-living.json`](../../../catalog/models/numbeo/get-country-cost-of-living.json) · Store page: https://www.sandbase.ai/model/numbeo/get-country-cost-of-living
