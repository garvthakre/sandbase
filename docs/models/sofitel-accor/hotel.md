# Sofitel Hotels & Resorts (Accor) Hotel API: pricing, parameters and code examples

`sofitel-accor/hotel` · data API · Sofitel Hotels & Resorts (Accor) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sofitel-hotels-resorts-accor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sofitel-accor%2Fhotel#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_hotels.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sofitel-accor/hotel", "rid": "1295"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sofitel-accor/hotel', {'rid': '1295'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sofitel-accor/hotel", {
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
	result, err := c.Run(ctx, "sofitel-accor/hotel", sandbase.Params{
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

Same call via the path form: `POST /v1/api/sofitel-accor/hotel` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rid` | string |  | Accor hotel id from list_hotels (e.g. 1295, B197). Pattern: ^[A-Za-z0-9]{3,6}$.  |
| `url` | string |  | Hotel page URL instead of rid; its locale wins. Pattern: ^https?://(www\.)?sofitel\.accor\.com/[a-z-]+/hotels/[A-Za-z0-9]{3,6}\.html.  |
| `locale` | string |  | Locale.  |

## Details

This API retrieves a Sofitel hotel's full profile using either its Accor hotel identifier (rid) or official hotel page URL. It returns contact details, geographical coordinates, check-in policies, star and guest ratings, amenities, dining outlet codes, and links for meetings or events.

### Use cases

- Verify check-in and check-out policies alongside property contact details for guest confirmations.
- Retrieve dining outlet codes needed to query menu and restaurant information.
- Extract available room codes and meeting page links to set up downstream availability queries.
- Display property coordinates, star ratings, and review summaries on travel booking portals.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sofitel-accor/hotel" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"rid": "1295"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Locale. |
| `rid` | string | No | Accor hotel id from list_hotels (e.g. 1295, B197). Pattern: ^[A-Za-z0-9]{3,6}$. |
| `url` | string | No | Hotel page URL instead of rid; its locale wins. Pattern: ^https?://(www\.)?sofitel\.accor\.com/[a-z-]+/hotels/[A-Za-z0-9]{3,6}\.html. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "PARIS",
    "country": "France",
    "postal_code": "75008",
    "street": "15, rue Boissy d'Anglas"
  },
  "amenities": [
    "bar"
  ],
  "bars": [
    {
      "code": "B001",
      "cuisine": null,
      "description": "This luxurious bar, bubbling with conversation, embodies the Parisian spirit. Elegantly designed by Didier Gomez, enjoy lunch or a cocktail surrounded by the...",
      "name": "The Bar du Faubourg",
      "url": "https://sofitel.accor.com/en/hotels/1295/B001.bar.html"
    }
  ],
  "breakfast": {
    "name": "Breakfast",
    "url": "https://sofitel.accor.com/en/hotels/1295/breakfast.html"
  },
  "check_in_time": "15:00",
  "check_out_time": "12:00",
  "description": "Between the very elegant Faubourg Saint-Honoré, the mythical avenue des Champs-Elysées and the prestigious Place de la Concorde, experience a 5-star spot wit...",
  "email": "H1295@sofitel.com",
  "geo": {
    "latitude": 48.868528,
    "longitude": 2.321506
  },
  "guest_rating": {
    "review_count": 1877,
    "value": 4.699999809265137
  },
  "locale": "en",
  "map_url": "https://www.google.com/maps?q=48.868528,2.321506",
  "meetings_url": "https://sofitel.accor.com/en/hotels/1295/meetings.html",
  "name": "Sofitel Paris le Faubourg",
  "observed_at_ms": 1798442675910,
  "offers": [],
  "restaurants": [
    {
      "code": "R003",
      "cuisine": null,
      "description": "The elegant Bar du Faubourg is a must-visit spot in the Faubourg Saint-Honoré. Whether it's lunch, chic snacks, afternoon tea, post-work tapas or evening coc...",
      "name": "The Bar du Faubourg",
      "url": "https://sofitel.accor.com/en/hotels/1295/R003.restaurant.html"
    }
  ],
  "rid": "1295",
  "room_codes": [
    "AP1"
  ],
  "star_rating": 5,
  "telephone": "+33 1/44941414",
  "url": "https://sofitel.accor.com/en/hotels/1295.html",
  "weddings_url": "https://sofitel.accor.com/en/hotels/1295/weddings.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rid` | The unique Accor hotel identifier (3 to 6 alphanumeric characters). |
| `address` | The physical location of the hotel, containing street, city, postal code, and country. |
| `geo.latitude` | Latitude coordinate of the property in decimal degrees. |
| `geo.longitude` | Longitude coordinate of the property in decimal degrees. |
| `check_in_time` | Standard check-in time formatted in 24-hour HH:MM. |
| `guest_rating.value` | Aggregated guest review score out of 5. |
| `guest_rating.review_count` | Total count of guest reviews submitted for the hotel. |
| `restaurants[].code` | Identifier for an on-site dining venue, used to look up specific restaurant details. |
| `bars[].code` | Identifier for an on-site bar or lounge venue. |
| `room_codes[]` | List of room type codes available at the property. |

### Notes

- You must supply either `rid` (e.g., '1295') or `url`; when providing `url`, the locale defined in the URL path takes precedence over the `locale` parameter.
- Dining outlet codes from `restaurants[].code` can be passed to [sofitel-accor/hotel-restaurant](hotel-restaurant.md) for full venue information.
- The returned `rid` confirms the identifier required for querying [sofitel-accor/hotel-rooms](hotel-rooms.md) and [sofitel-accor/hotel-prices](hotel-prices.md).
- Hotel ownership and management company data are not published by the source and will not appear in the response.
- Data comes from Sofitel Hotels & Resorts (Accor) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sofitel-accor/hotel.json`](../../../catalog/models/sofitel-accor/hotel.json) · Store page: https://www.sandbase.ai/model/sofitel-accor/hotel
