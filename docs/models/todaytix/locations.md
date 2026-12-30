# TodayTix Locations API: pricing, parameters and code examples

`todaytix/locations` · data API · TodayTix · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/todaytix.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=todaytix%2Flocations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

First hop of discovery: resolve a city name to a TodayTix location id, timezone and currency.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=todaytix%2Flocations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=todaytix%2Flocations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "todaytix/locations"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('todaytix/locations', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("todaytix/locations", {});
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
	result, err := c.Run(ctx, "todaytix/locations", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/todaytix/locations` with the body above minus `model`.

## Details

Returns a list of all cities and markets where TodayTix operates, including geographic coordinates, regional currencies, and local timezones. It requires no request parameters.

### Use cases

- Resolve a target city to its integer location ID for filtering events in todaytix/search-shows.
- Retrieve local currency codes, currency symbols, and IANA timezones to format pricing and event schedules.
- Obtain city center coordinates to center regional maps or calculate proximity.
- Check if ticket prices in a given market include customer fees before displaying totals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/todaytix/locations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "locations": [
    {
      "abbr": "NYC",
      "all_shows_url": "https://www.todaytix.com/nyc/category/all-shows",
      "country_code": "US",
      "currency": "USD",
      "currency_symbol": "$",
      "entry_id": "4Un73OICXQRCcKvuvZWHmB",
      "id": 1,
      "includes_fees": true,
      "latitude": 40.7641667,
      "locale": "en_US",
      "longitude": -73.9563889,
      "name": "New York",
      "seo_name": "nyc",
      "timezone": "America/New_York"
    }
  ],
  "observed_at_ms": 1798473151733,
  "source_url": "https://content-service.todaytix.com/api/v3/locations?includeAllFields=true"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of locations returned in the response. |
| `locations[].id` | Unique integer identifier for the city or market, used as location_id in downstream endpoints. |
| `locations[].name` | Display name of the city or market. |
| `locations[].country_code` | Two-letter ISO 3166-1 alpha-2 country code. |
| `locations[].currency` | Three-letter ISO 4217 currency code used for purchases in this city. |
| `locations[].timezone` | IANA timezone database identifier for the location. |
| `locations[].latitude` | Geographic latitude of the market center in decimal degrees. |
| `locations[].longitude` | Geographic longitude of the market center in decimal degrees. |
| `locations[].includes_fees` | Boolean flag indicating whether ticket prices shown in this location already include service fees. |
| `locations[].all_shows_url` | Direct URL to the public web listing for all shows in this city. |

### Notes

- This endpoint takes no query parameters and returns all active markets in a single payload without pagination.
- Use the integer from `locations[].id` as the `location_id` parameter when querying [todaytix/search-shows](search-shows.md).
- Data comes from TodayTix and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/todaytix/locations.json`](../../../catalog/models/todaytix/locations.json) · Store page: https://www.sandbase.ai/model/todaytix/locations
