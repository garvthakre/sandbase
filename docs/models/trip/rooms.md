# Trip.com Rooms API: pricing, parameters and code examples

`trip/rooms` · data API · Trip.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trip-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trip%2Frooms#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read published room types, bed descriptions and room features.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trip%2Frooms#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trip%2Frooms#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trip/rooms", "url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trip/rooms', {'url': 'https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trip/rooms", {
  "url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/"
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
	result, err := c.Run(ctx, "trip/rooms", sandbase.Params{
		"url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/trip/rooms` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Pattern: ^https://www\.trip\.com/hotels/[a-z0-9-]+-hotel-detail-[0-9]+/[a-z0-9-]+/?$.  |

## Details

The Trip.com Rooms API extracts published room configurations and amenities for a specific hotel property. It takes a Trip.com hotel detail URL as input and returns room identifiers, names, bed setups, and features. This endpoint does not provide live booking availability or pricing.

### Use cases

- Cataloging standard room layouts and bedding configurations across hotel properties.
- Auditing listed in-room amenities and features such as Wi-Fi and air conditioning.
- Mapping Trip.com room identifiers to internal room category databases.
- Displaying static room type profiles on accommodation directory pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trip/rooms" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Pattern: ^https://www\.trip\.com/hotels/[a-z0-9-]+-hotel-detail-[0-9]+/[a-z0-9-]+/?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": false,
  "observed_at_ms": 1798476607321,
  "records": [
    {
      "availability": null,
      "beds": "1 Queen bed",
      "features": [
        "Free Wi-Fi"
      ],
      "name": "Deluxe Double Room - Non-Smoking",
      "price": null,
      "room_id": "526966712"
    }
  ],
  "source_url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/",
  "warnings": [
    "Published directory/profile content only. No date-specific availability, offers, tax-inclusive totals or booking. Room types do not establish vacancy. Source..."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `complete` | A boolean indicating whether the room data collection process finished completely. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the hotel room data was captured. |
| `records` | A list containing the published room categories found for the hotel. |
| `records[].room_id` | The unique numerical identifier string assigned to the room type. |
| `records[].name` | The full published name of the room type, including smoking status if specified. |
| `records[].beds` | A text description of the bed count and bed sizes present in the room. |
| `records[].features` | A list of strings detailing standard amenities and inclusions for the room type. |
| `records[].price` | The room price, which is null because this endpoint only returns catalog data without rates. |
| `records[].availability` | The real-time availability status, which is null because this endpoint does not assess vacancy. |
| `source_url` | The canonical Trip.com hotel details URL that was queried. |

### Notes

- The url parameter must match the pattern ^https://www\.trip\.com/hotels/[a-z0-9-]+-hotel-detail-[0-9]+/[a-z0-9-]+/?$.
- The price and availability fields always return null since this endpoint only pulls static room profile metadata.
- For general hotel profile data or stay rules, see [trip/hotel](hotel.md) and [trip/policies](policies.md).
- Data comes from Trip.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trip/rooms.json`](../../../catalog/models/trip/rooms.json) · Store page: https://www.sandbase.ai/model/trip/rooms
