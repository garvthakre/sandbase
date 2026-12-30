# Kaspi.kz marketplace Cities API: pricing, parameters and code examples

`kaspi-kz/cities` · data API · Kaspi.kz marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kaspi-kz-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kaspi-kz%2Fcities#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a city name such as Almaty, Астана or Shymkent into the city_id the catalogue functions need.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fcities#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kaspi-kz%2Fcities#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kaspi-kz/cities"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kaspi-kz/cities', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kaspi-kz/cities", {});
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
	result, err := c.Run(ctx, "kaspi-kz/cities", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kaspi-kz/cities` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Substring matched against id, code and names in any locale; omit for the full list.  |

## Details

This API returns the registry of Kazakhstan cities available on Kaspi.kz, including city identifiers, localized names, coordinates, and storefront URLs. It accepts an optional substring search parameter to filter records across names, codes, and IDs. If the query parameter is omitted, the endpoint returns the complete list of cities.

### Use cases

- Resolving a city name into the city_id required by catalog and product lookup endpoints.
- Building city selector interfaces localized in Russian, English, or Kazakh.
- Mapping city boundaries or centers using latitude and longitude coordinates.
- Constructing localized Kaspi.kz marketplace shop URLs for specific municipalities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kaspi-kz/cities" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Substring matched against id, code and names in any locale; omit for the full list. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cities": [
    {
      "center_latitude": 43.21468718995892,
      "center_longitude": 76.75928588040259,
      "code": "abai",
      "id": "195253200",
      "name": "Абай (Алмат.обл)",
      "name_en": "Abai",
      "name_kz": "Абай (Алмат.обл)",
      "popular": false,
      "url": "https://kaspi.kz/shop/abai/"
    }
  ],
  "count": 346,
  "country": "KZ",
  "observed_at_ms": 1798473998322,
  "query": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cities[].id` | Unique numeric string identifying the city across Kaspi.kz endpoints. |
| `cities[].code` | URL-friendly text slug representing the city. |
| `cities[].name` | Default city name, commonly in Russian with administrative district details. |
| `cities[].name_en` | City name transliterated or translated into English. |
| `cities[].name_kz` | City name in Kazakh. |
| `cities[].center_latitude` | Geographic latitude of the city center in decimal degrees. |
| `cities[].center_longitude` | Geographic longitude of the city center in decimal degrees. |
| `cities[].popular` | Boolean flag indicating whether the city is designated as a major or high-traffic location. |
| `cities[].url` | Direct URL to the city-specific Kaspi shop catalog. |
| `count` | Total number of city records returned in the response array. |

### Notes

- The optional `query` parameter matches substrings against `id`, `code`, and all language variants of the city name.
- Omit the `query` parameter or pass an empty JSON body to retrieve the entire registry.
- City `id` values retrieved from this endpoint are required parameters when querying localized endpoints like [kaspi-kz/search-products](search-products.md) and [kaspi-kz/offers](offers.md).
- Data comes from Kaspi.kz marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kaspi-kz/cities.json`](../../../catalog/models/kaspi-kz/cities.json) · Store page: https://www.sandbase.ai/model/kaspi-kz/cities
