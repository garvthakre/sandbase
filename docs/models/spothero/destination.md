# SpotHero parking Destination API: pricing, parameters and code examples

`spothero/destination` · data API · SpotHero parking · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/spothero-parking.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=spothero%2Fdestination#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Resolve a destination id to coordinates before search_parking, or show a venue's typical price ranges.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fdestination#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=spothero%2Fdestination#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "spothero/destination", "destination_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('spothero/destination', {'destination_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("spothero/destination", {
  "destination_id": 10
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
	result, err := c.Run(ctx, "spothero/destination", sandbase.Params{
		"destination_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/spothero/destination` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `destination_id` | number | yes | SpotHero destination id (e.g. 2 United Center, 583 O'Hare); from `destination_id` fields of events, airports or a pasted `/search?kind=destination&id=` URL.  |

## Details

This API returns location details and average parking rate ranges for a SpotHero destination, such as a venue, airport, or neighborhood. It requires a numeric destination identifier as input. The response provides geographic coordinates, address details, time zone data, and estimated price ranges across categories like commuter, event, and overnight parking.

### Use cases

- Resolve a destination identifier into latitude and longitude coordinates before searching for nearby parking availability.
- Display typical parking cost ranges for venues, theaters, or stadiums on an event guide page.
- Check whether a venue is currently flagged as having upcoming scheduled events.
- Obtain direct landing page URLs for a specific destination to direct users to parking reservation pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/spothero/destination" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"destination_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `destination_id` | number | Yes | SpotHero destination id (e.g. 2 United Center, 583 O'Hare); from `destination_id` fields of events, airports or a pasted `/search?kind=destination&id=` URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "can_have_events": false,
  "city": "Chicago",
  "city_slug": "chicago",
  "destination_id": 10,
  "has_upcoming_events": false,
  "is_airport": false,
  "latitude": 41.911328,
  "longitude": -87.635425,
  "monthly_enabled": false,
  "observed_at_ms": 1798473138793,
  "postal_code": "60614",
  "price_ranges": {
    "airport": null,
    "commuter": {
      "high": "21.00",
      "low": "12.00"
    },
    "currency": "USD",
    "event": {
      "high": "24.00",
      "low": "22.00"
    },
    "monthly": null,
    "overnight": {
      "high": "35.00",
      "low": "26.50"
    },
    "weekend": {
      "high": "24.50",
      "low": "20.00"
    }
  },
  "relative_url": "second-city-parking",
  "search_url": "https://spothero.com/search?kind=destination&id=10",
  "source_url": "https://spothero.com/api/v1/destinations/10/?include=can_have_events%2Chas_upcoming_events%2Cdestination%2Cairport%2Cspothero_city_slug",
  "state": "IL",
  "street_address": "230 West North Avenue",
  "time_zone": "America/Chicago",
  "title": "Second City",
  "url": "https://spothero.com/destination/chicago/second-city-parking"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `destination_id` | The unique numeric identifier for the destination. |
| `title` | The display name of the venue, airport, or destination point of interest. |
| `latitude` | The latitude coordinate of the destination in decimal degrees. |
| `longitude` | The longitude coordinate of the destination in decimal degrees. |
| `street_address` | The street address where the destination is located. |
| `time_zone` | The IANA time zone identifier for the destination location, such as America/Chicago. |
| `has_upcoming_events` | Boolean indicating whether the destination currently has upcoming scheduled events. |
| `price_ranges.currency` | The three-letter currency code for the price range values, such as USD. |
| `price_ranges.commuter.low` | The advertised low-end commuter parking rate as a decimal string, or null if unavailable. |

### Notes

- You can find valid identifiers using [spothero/search-destinations](search-destinations.md).
- Values in price_ranges represent advertised averages across typical rate categories, not real-time quotes; use [spothero/search-parking](search-parking.md) to get exact reservation pricing.
- Rate categories that do not apply to the destination, such as airport or monthly parking, evaluate to null.
- Supplying an unknown or invalid identifier returns a not_found error response.
- Data comes from SpotHero parking and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/spothero/destination.json`](../../../catalog/models/spothero/destination.json) · Store page: https://www.sandbase.ai/model/spothero/destination
