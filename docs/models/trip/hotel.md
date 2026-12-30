# Trip.com Hotel API: pricing, parameters and code examples

`trip/hotel` · data API · Trip.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/trip-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=trip%2Fhotel#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read hotel identity, street address, description and published property facts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=trip%2Fhotel#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=trip%2Fhotel#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "trip/hotel", "url": "https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('trip/hotel', {'url': 'https://www.trip.com/hotels/tokyo-hotel-detail-129054778/koko-hotel-tokyo-nishikasai/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("trip/hotel", {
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
	result, err := c.Run(ctx, "trip/hotel", sandbase.Params{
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

Same call via the path form: `POST /v1/api/trip/hotel` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Pattern: ^https://www\.trip\.com/hotels/[a-z0-9-]+-hotel-detail-[0-9]+/[a-z0-9-]+/?$.  |

## Details

This API retrieves static hotel profile details from Trip.com, including the property name, identifier, address, narrative description, and key operational facts. It requires a canonical Trip.com hotel detail URL containing the hotel ID. It returns published directory content and does not provide live rates, booking quotes, or stay availability.

### Use cases

- Populating internal accommodation directories with standardized property addresses and descriptions.
- Extracting structural property metadata such as opening year and total room counts.
- Validating property identity and location against existing accommodation datasets.
- Displaying static hotel overview text and location details on travel itinerary summaries.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/trip/hotel" \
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
  "observed_at_ms": 1798476604938,
  "records": [
    {
      "address": "6-chōme-17-9 Nishikasai, Edogawa Ward, Tokyo, 134-0088, Japan",
      "availability": null,
      "description": "With a stay at KOKO HOTEL Tokyo Nishikasai in Tokyo (Edogawa), you'll be within a 10-minute drive of Tokyo Bay and Tokyo Disneyland®. This hotel is 3.9 mi (6...",
      "facts": [
        "Opened: 2025"
      ],
      "hotel_id": "129054778",
      "name": "KOKO HOTEL Tokyo Nishikasai"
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
| `observed_at_ms` | Unix timestamp in milliseconds recording when the property data was observed. |
| `records[].hotel_id` | Unique numeric identifier assigned to the property by Trip.com. |
| `records[].name` | Official published name of the hotel property. |
| `records[].address` | Full street address of the property, including district, city, postal code, and country. |
| `records[].description` | Published summary text detailing the hotel, its location, and proximity to landmarks. |
| `records[].facts[]` | Key property characteristics, such as opening year and room counts, formatted as key-value strings. |
| `records[].availability` | Booking availability status, which is null because this endpoint does not query date-specific stays. |
| `source_url` | Target Trip.com URL queried for the request. |
| `warnings[]` | Informational messages indicating operational constraints or omitted fields like pricing. |

### Notes

- The input `url` must adhere to the standard Trip.com detail format: `https://www.trip.com/hotels/<city>-hotel-detail-<id>/<slug>/`.
- This endpoint does not support dates or guest counts and will not return pricing or vacancies.
- For room-level structures or property guidelines, consult [trip/rooms](rooms.md) and [trip/policies](policies.md).
- Data comes from Trip.com and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/trip/hotel.json`](../../../catalog/models/trip/hotel.json) · Store page: https://www.sandbase.ai/model/trip/hotel
