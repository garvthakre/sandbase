# SpotHero parking Airports API: pricing, parameters and code examples

`spothero/airports` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Fairports#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up an airport's IATA code or destination id before search_airport_parking or destination.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fairports#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fairports#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/airports"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/airports', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/airports", {});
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
	result, err := c.Run(ctx, "spothero/airports", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spothero/airports` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Query.  |

## Details

This API returns the list of airports across the US and Canada where parking reservations are available, including identifiers, coordinates, and local time zones. It accepts an optional search query string to filter airports by code, name, or city. Sending an empty request returns all supported airport locations.

### Use cases

- Looking up an airport's internal destination ID before calling the airport parking search endpoint.
- Populating an airport autocomplete or selector menu in a travel booking form.
- Mapping supported airport parking locations using geographic coordinates.
- Retrieving the official IANA time zone for an airport by its IATA code.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/airports" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "airport_count": 112,
  "airports": [
    {
      "city": "Chicago",
      "city_slug": "chicago",
      "destination_id": 583,
      "iata": "ORD",
      "latitude": 41.97671486983269,
      "longitude": -87.8842329447998,
      "name": "O'Hare International Airport",
      "time_zone": "America/Chicago",
      "url": "https://spothero.com/airport/chicago/ord-parking"
    }
  ],
  "observed_at_ms": 1798473138495,
  "query": null,
  "source_url": "https://spothero.com/api/v1/airports/",
  "total_count": 112
}
```

### Response fields

| Field | Meaning |
|---|---|
| `airports[].destination_id` | Unique integer identifier for the airport, used as an input in destination and parking queries. |
| `airports[].iata` | Standard three-letter IATA airport code. |
| `airports[].name` | Full name of the airport. |
| `airports[].city` | Name of the city where the airport is located or categorized. |
| `airports[].latitude` | Geographic latitude of the airport in decimal degrees. |
| `airports[].longitude` | Geographic longitude of the airport in decimal degrees. |
| `airports[].time_zone` | IANA time zone identifier for the airport's local time. |
| `airports[].url` | Direct URL to the airport's public parking landing page. |
| `total_count` | Total number of airports returned in the response. |

### Notes

- The `query` parameter performs a case-insensitive substring match across airport IATA codes, names, and cities.
- An empty request payload `{}` returns all active airports without pagination.
- Use the returned `destination_id` to query [spothero/destination](destination.md) or [spothero/search-airport-parking](search-airport-parking.md).
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/airports.json`](../../../catalog/models/spothero/airports.json) · Store page: https://www.sandbase.ai/model/spothero/airports
