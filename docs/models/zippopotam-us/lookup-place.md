# Zippopotam.us Postal Code Lookup Place API: pricing, parameters and code examples

`zippopotam-us/lookup-place` · data API · Zippopotam.us Postal Code Lookup · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zippopotam-us-postal-code-lookup.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zippopotam-us%2Flookup-place#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use when you have a country, state abbreviation, and city name and want all associated postal codes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zippopotam-us%2Flookup-place#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zippopotam-us%2Flookup-place#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zippopotam-us/lookup-place", "country": "US", "place": "Beverly Hills", "state": "CA"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zippopotam-us/lookup-place', {'country': 'US', 'place': 'Beverly Hills', 'state': 'CA'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zippopotam-us/lookup-place", {
  "country": "US",
  "place": "Beverly Hills",
  "state": "CA"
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
	result, err := c.Run(ctx, "zippopotam-us/lookup-place", sandbase.Params{
		"country": "US",
		"place": "Beverly Hills",
		"state": "CA",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zippopotam-us/lookup-place` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `place` | string | yes | City or place name (e.g. 'Beverly Hills').  |
| `state` | string | yes | State or region abbreviation (e.g. 'CA').  |
| `country` | string | yes | 2-letter ISO 3166-1 alpha-2 country code (e.g. 'US'). Pattern: ^[A-Za-z]{2}$.  |

## Details

This API returns all postal codes and geographic coordinates associated with a specific city or region. It requires a two-letter ISO country code, a state or region abbreviation, and a place name. The response details matching postal codes alongside full names for the country and state.

### Use cases

- Populate all valid ZIP codes for a city during customer address entry.
- Retrieve latitude and longitude coordinates for mapping city coverage areas.
- Verify whether a city and state combination contains multiple postal delivery areas.
- Define regional boundaries and delivery zones based on city-level postal code lists.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zippopotam-us/lookup-place" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"country": "US", "place": "Beverly Hills", "state": "CA"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | Yes | 2-letter ISO 3166-1 alpha-2 country code (e.g. 'US'). Pattern: ^[A-Za-z]{2}$. |
| `place` | string | Yes | City or place name (e.g. 'Beverly Hills'). |
| `state` | string | Yes | State or region abbreviation (e.g. 'CA'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "United States",
  "country_code": "US",
  "place_name": "Beverly Hills",
  "places": [
    {
      "latitude": 33.7866,
      "longitude": -118.2987,
      "place_name": "Beverly Hills",
      "postal_code": "90209"
    }
  ],
  "state": "California",
  "state_abbreviation": "CA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Full name of the queried country. |
| `country_code` | Two-letter ISO 3166-1 alpha-2 country code. |
| `place_name` | Queried name of the city or locality. |
| `state` | Full name of the state or region. |
| `state_abbreviation` | Standard two-letter abbreviation or code for the state or region. |
| `places[]` | List of postal code records associated with the specified city. |
| `places[].postal_code` | Postal code or ZIP code string. |
| `places[].latitude` | Latitude coordinate of the postal code area in decimal degrees. |
| `places[].longitude` | Longitude coordinate of the postal code area in decimal degrees. |

### Notes

- The country parameter must be a 2-letter ISO 3166-1 alpha-2 code (e.g., 'US').
- Latitude and longitude coordinates are expressed as floating-point numbers in decimal degrees.
- To look up location details starting from a postal code instead of a place name, use [zippopotam-us/lookup-postal-code](lookup-postal-code.md).
- Data comes from Zippopotam.us Postal Code Lookup and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zippopotam-us/lookup-place.json`](../../../catalog/models/zippopotam-us/lookup-place.json) · Store page: https://www.sandbase.ai/model/zippopotam-us/lookup-place
