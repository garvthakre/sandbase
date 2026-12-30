# Sofitel Hotels & Resorts (Accor) Hotel Rooms API: pricing, parameters and code examples

`sofitel-accor/hotel-rooms` · data API · Sofitel Hotels & Resorts (Accor) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sofitel-hotels-resorts-accor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sofitel-accor%2Fhotel-rooms#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For room names and codes (the codes match hotel_prices offers).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel-rooms#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel-rooms#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sofitel-accor/hotel-rooms", "rid": "1295"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sofitel-accor/hotel-rooms', {'rid': '1295'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sofitel-accor/hotel-rooms", {
  "rid": "1295"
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
	result, err := c.Run(ctx, "sofitel-accor/hotel-rooms", sandbase.Params{
		"rid": "1295",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sofitel-accor/hotel-rooms` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rid` | string | yes | Pattern: ^[A-Za-z0-9]{3,6}$.  |
| `locale` | string |  | Locale.  |
| `room_type` | string |  | Room type.  |

## Details

This API returns the room catalogue for a single Sofitel hotel, including room codes, titles, bed configurations, sizes, and booking URLs. It requires a hotel identifier (`rid`) and supports optional filtering by room type and language locale. The returned room codes map directly to inventory and rate offers in pricing endpoints.

### Use cases

- Resolving room product codes from pricing data into full descriptive titles and specifications.
- Displaying a hotel's available room layouts with photos, surface areas, and maximum occupancies.
- Generating direct booking or detailed landing page links for specific room types.
- Filtering hotel inventory for specific room classifications such as family-friendly or eco-certified spaces.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sofitel-accor/hotel-rooms" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rid": "1295"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Locale. |
| `rid` | string | Yes | Pattern: ^[A-Za-z0-9]{3,6}$. |
| `room_type` | string | No | Room type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "locale": "en",
  "observed_at_ms": 1798437965322,
  "rid": "1295",
  "room_type": "ALL",
  "rooms": [
    {
      "booking_url": "https://all.accor.com/lien_externe.svlt?code_langue=en&goto=wl_intpartner_search&productCode=QEB&origin=sofitel&destination=1295&hideHotelDetails=yes",
      "code": "QEB",
      "details_url": "https://sofitel.accor.com/en/hotels/1295/QEB.room.html",
      "eco_certified": false,
      "family_friendly": false,
      "image_url": "https://m.ahstatic.com/is/image/accorhotels/aja_p_3400-42?fmt=jpg&op_usm=1.75,0.3,2,0&resMode=sharp2&iccEmbed=true&icc=sRGB&dpr=on,1.5&wid=335&qlt=80",
      "key_information": [
        "Queen size bed(s) x 1"
      ],
      "title": "SUPERIOR ROOM - Double size bed - Didier Gomezdesign"
    }
  ],
  "source_url": "https://aem-api.accor.com//content/sling/servlets/ace/callouts/v3/callout-room-container.api.json?brand=sofitel&locale=en&hotelId=1295&variation=carousel&fil..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of room objects returned in the response. |
| `rid` | The unique hotel identifier code matching the request. |
| `rooms[].code` | The product code identifying the specific room type, such as QEB or TWA. |
| `rooms[].title` | The full marketing and descriptive title of the room. |
| `rooms[].key_information` | List of core room attributes including bed configuration, surface area in square meters and feet, and maximum guest capacity. |
| `rooms[].eco_certified` | Boolean flag indicating whether the room holds an environmental certification. |
| `rooms[].family_friendly` | Boolean flag indicating whether the room is designated as suitable for families. |
| `rooms[].image_url` | Absolute URL pointing to a photograph of the room. |
| `rooms[].booking_url` | External URL linking directly to the partner booking engine search for this room product. |
| `rooms[].details_url` | Web page URL hosting full details and specifications for the room. |

### Notes

- The `rid` parameter must be an alphanumeric string of 3 to 6 characters.
- Room product codes returned in `rooms[].code` correspond directly to the offer codes in [sofitel-accor/hotel-prices](hotel-prices.md).
- If the provided `rid` is invalid or unknown, the API returns a not_found error; if the hotel has no rooms matching the requested `room_type`, `rooms` returns an empty array.
- Data comes from Sofitel Hotels & Resorts (Accor) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sofitel-accor/hotel-rooms.json`](../../../catalog/models/sofitel-accor/hotel-rooms.json) · Store page: https://www.sandbase.ai/model/sofitel-accor/hotel-rooms
