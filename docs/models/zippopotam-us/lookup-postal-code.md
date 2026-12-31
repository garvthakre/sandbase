# Zippopotam.us Postal Code Lookup Location Details API: pricing, parameters and code examples

`zippopotam-us/lookup-postal-code` · data API · Zippopotam.us Postal Code Lookup · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zippopotam-us-postal-code-lookup.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zippopotam-us%2Flookup-postal-code#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use when you have a 2-letter ISO country code and a postal/ZIP code and need the matching city, state, and coordinates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zippopotam-us%2Flookup-postal-code#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zippopotam-us%2Flookup-postal-code#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zippopotam-us/lookup-postal-code", "country": "US", "postal_code": "90210"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zippopotam-us/lookup-postal-code', {'country': 'US', 'postal_code': '90210'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zippopotam-us/lookup-postal-code", {
  "country": "US",
  "postal_code": "90210"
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
	result, err := c.Run(ctx, "zippopotam-us/lookup-postal-code", sandbase.Params{
		"country": "US",
		"postal_code": "90210",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zippopotam-us/lookup-postal-code` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `country` | string | yes | 2-letter ISO 3166-1 alpha-2 country code (e.g. 'US', 'DE', 'FR'). Pattern: ^[A-Za-z]{2}$.  |
| `postal_code` | string | yes | Postal or ZIP code (e.g. '90210').  |

## Details

This API returns geographic location details, including place names, administrative regions, and coordinates, for a specified postal code. It requires a two-letter ISO 3166-1 alpha-2 country code and a postal or ZIP code string. The response returns the country metadata alongside an array of matching localities.

### Use cases

- Auto-filling city and state fields during e-commerce checkout when a user enters their ZIP code.
- Obtaining latitude and longitude coordinates to position a map view over a user's postal district.
- Verifying that a user-submitted postal code corresponds to an actual city and administrative region.
- Standardizing address records by matching postal codes to official state and place names.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zippopotam-us/lookup-postal-code" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "US", "postal_code": "90210"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | Yes | 2-letter ISO 3166-1 alpha-2 country code (e.g. 'US', 'DE', 'FR'). Pattern: ^[A-Za-z]{2}$. |
| `postal_code` | string | Yes | Postal or ZIP code (e.g. '90210'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "United States",
  "country_code": "US",
  "places": [
    {
      "latitude": 34.0901,
      "longitude": -118.4065,
      "place_name": "Beverly Hills",
      "state": "California",
      "state_abbreviation": "CA"
    }
  ],
  "postal_code": "90210"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | The full common name of the country. |
| `country_code` | The two-letter ISO 3166-1 alpha-2 country code. |
| `postal_code` | The postal or ZIP code submitted in the query. |
| `places[]` | A list of geographic localities associated with the given postal code. |
| `places[].place_name` | The name of the city, town, or locality. |
| `places[].state` | The full name of the state, province, or primary administrative region. |
| `places[].state_abbreviation` | The standard short code or abbreviation for the state or administrative region. |
| `places[].latitude` | The geographic latitude of the place, formatted as a decimal number. |
| `places[].longitude` | The geographic longitude of the place, formatted as a decimal number. |

### Notes

- The `country` input must be an exact two-letter ISO 3166-1 alpha-2 code (such as 'US' or 'DE').
- A single postal code can return multiple items in the `places` array when multiple localities share the same postal boundary.
- To query postal codes by place and state name instead, use [zippopotam-us/lookup-place](lookup-place.md).
- Data comes from Zippopotam.us Postal Code Lookup and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zippopotam-us/lookup-postal-code.json`](../../../catalog/models/zippopotam-us/lookup-postal-code.json) · Store page: https://www.sandbase.ai/model/zippopotam-us/lookup-postal-code
