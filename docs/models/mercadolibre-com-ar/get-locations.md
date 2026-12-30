# Mercado Libre Argentina Get Locations API: pricing, parameters and code examples

`mercadolibre-com-ar/get-locations` · data API · Mercado Libre Argentina · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercado-libre-argentina.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mercadolibre-com-ar%2Fget-locations#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Resolving official Mercado Libre Argentina state and city IDs for regional catalog or classifieds filtering.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mercadolibre-com-ar%2Fget-locations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mercadolibre-com-ar%2Fget-locations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mercadolibre-com-ar/get-locations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mercadolibre-com-ar/get-locations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mercadolibre-com-ar/get-locations", {});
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
	result, err := c.Run(ctx, "mercadolibre-com-ar/get-locations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mercadolibre-com-ar/get-locations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `state_id` | string |  | Optional Argentina state ID (e.g. 'AR-C'). Omit to list all states.  |

## Details

This API returns Mercado Libre Argentina location hierarchies and regional metadata, including province and city listings, currency codes, and time zone information. It accepts an optional state_id parameter to fetch municipalities and coordinates within a specific province, or returns top-level provinces when omitted.

### Use cases

- Populate location dropdown menus for Argentina provinces and cities in regional search interfaces.
- Resolve official Mercado Libre location IDs to apply geographic filters to marketplace listings.
- Determine default currency, locale, and time zone settings for Argentine buyers and sellers.
- Retrieve coordinate data for specific Argentine regions to power map-based search features.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mercadolibre-com-ar/get-locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `state_id` | string | No | Optional Argentina state ID (e.g. 'AR-C'). Omit to list all states. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country_id": "AR",
  "country_name": "Argentina",
  "currency_id": "ARS",
  "latitude": null,
  "locale": "es_AR",
  "locations": [
    {
      "id": "TUxBUEJSQWwyMzA1",
      "name": "Brasil"
    }
  ],
  "longitude": null,
  "returned": 35,
  "scope": "country",
  "state_id": null,
  "state_name": null,
  "time_zone": "GMT-03:00",
  "url": "https://api.mercadolibre.com/classified_locations/countries/AR"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country_id` | The two-letter country code for Argentina (AR). |
| `country_name` | The full name of the country. |
| `currency_id` | The standard three-letter currency code used in the region (ARS). |
| `locale` | The regional language and locale format code (es_AR). |
| `locations[].id` | The unique Mercado Libre identifier string for the province or municipal area. |
| `locations[].name` | The display name of the province or municipal area. |
| `returned` | The total number of location records returned in the locations array. |
| `scope` | The geographic scope of the request, such as country or state. |
| `time_zone` | The local time zone expressed as a GMT offset (e.g. GMT-03:00). |

### Notes

- Omit state_id to retrieve the full list of Argentine provinces, or supply a state code (e.g. 'AR-C') to list sub-municipalities and coordinates.
- When querying at the country level (state_id omitted), state_id, state_name, latitude, and longitude return as null.
- To retrieve general site defaults and settings for this domain, refer to [mercadolibre-com-ar/get-site-overview](get-site-overview.md).
- Data comes from Mercado Libre Argentina and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mercadolibre-com-ar/get-locations.json`](../../../catalog/models/mercadolibre-com-ar/get-locations.json) · Store page: https://www.sandbase.ai/model/mercadolibre-com-ar/get-locations
