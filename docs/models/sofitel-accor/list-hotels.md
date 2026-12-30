# Sofitel Hotels & Resorts (Accor) List Hotels API: pricing, parameters and code examples

`sofitel-accor/list-hotels` · data API · Sofitel Hotels & Resorts (Accor) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sofitel-hotels-resorts-accor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sofitel-accor%2Flist-hotels#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find a hotel's rid; every other function needs it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Flist-hotels#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Flist-hotels#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sofitel-accor/list-hotels"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sofitel-accor/list-hotels', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sofitel-accor/list-hotels", {});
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
	result, err := c.Run(ctx, "sofitel-accor/list-hotels", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sofitel-accor/list-hotels` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Site locale (first path segment). Names and city labels follow it.  |
| `country` | string |  | Case-insensitive country name exactly as the directory labels it (e.g. "France", "United Arab Emirates"). Omit for all hotels.  |

## Details

This API returns the complete directory of Sofitel Hotels & Resorts properties, including their Accor hotel identifiers, names, locations, brand page URLs, and amenity badges. It accepts an optional country name to filter properties and an optional locale code to localize city and property labels. All hotels are returned in a single payload without pagination.

### Use cases

- Lookup the Accor hotel identifier (rid) required by downstream detail, room, and pricing endpoints.
- Catalog all Sofitel properties located within a specific destination country.
- Filter the brand portfolio for eco-certified or family-friendly hotel locations.
- Extract official hotel website URLs for deep linking into individual property pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sofitel-accor/list-hotels" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Case-insensitive country name exactly as the directory labels it (e.g. "France", "United Arab Emirates"). Omit for all hotels. |
| `locale` | string | No | Site locale (first path segment). Names and city labels follow it. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 111,
  "countries": [
    "Algeria"
  ],
  "country_filter": null,
  "hotels": [
    {
      "badges": [
        "Family friendly"
      ],
      "city": "AMSTERDAM",
      "country": "Netherlands",
      "eco_certified": true,
      "family_friendly": true,
      "location_text": "AMSTERDAM, Netherlands",
      "name": "Sofitel Legend The Grand Amsterdam",
      "rid": "2783",
      "url": "https://sofitel.accor.com/en/hotels/2783.html"
    }
  ],
  "locale": "en",
  "observed_at_ms": 1798437967683,
  "source_url": "https://sofitel.accor.com/en/hotels.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of hotel properties included in the response. |
| `countries[]` | List of valid country name strings accepted by the country filter. |
| `country_filter` | The country filter applied to the query, or null if all global properties were returned. |
| `hotels[].rid` | The unique Accor property identifier string needed for hotel-specific endpoints. |
| `hotels[].name` | The full display name of the hotel. |
| `hotels[].city` | The uppercase name of the city where the property is located. |
| `hotels[].country` | The country where the property is located. |
| `hotels[].eco_certified` | A boolean flag indicating whether the property holds sustainability or eco-certification badges. |
| `hotels[].family_friendly` | A boolean flag indicating whether the property is categorized as family friendly. |
| `hotels[].url` | The direct web address to the hotel's overview page on the Accor website. |

### Notes

- The response delivers all matching hotels at once with no pagination parameters.
- The country filter matches case-insensitively against the exact country names listed in the countries array.
- Use the extracted `hotels[].rid` values to query property-level endpoints such as [sofitel-accor/hotel](hotel.md) or [sofitel-accor/hotel-prices](hotel-prices.md).
- Data comes from Sofitel Hotels & Resorts (Accor) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sofitel-accor/list-hotels.json`](../../../catalog/models/sofitel-accor/list-hotels.json) · Store page: https://www.sandbase.ai/model/sofitel-accor/list-hotels
