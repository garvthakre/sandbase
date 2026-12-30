# Sofitel Hotels & Resorts (Accor) Hotel Restaurant API: pricing, parameters and code examples

`sofitel-accor/hotel-restaurant` · data API · Sofitel Hotels & Resorts (Accor) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sofitel-hotels-resorts-accor.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sofitel-accor%2Fhotel-restaurant#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

With an outlet code from hotel (R00n restaurants, B00n bars).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel-restaurant#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sofitel-accor%2Fhotel-restaurant#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sofitel-accor/hotel-restaurant", "outlet_code": "R002", "rid": "1295"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sofitel-accor/hotel-restaurant', {'outlet_code': 'R002', 'rid': '1295'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sofitel-accor/hotel-restaurant", {
  "outlet_code": "R002",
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
	result, err := c.Run(ctx, "sofitel-accor/hotel-restaurant", sandbase.Params{
		"outlet_code": "R002",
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

Same call via the path form: `POST /v1/api/sofitel-accor/hotel-restaurant` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `rid` | string | yes | Pattern: ^[A-Za-z0-9]{3,6}$.  |
| `locale` | string |  | Locale.  |
| `outlet_code` | string | yes | R002 (restaurant) or B001 (bar) from hotel.restaurants[].code / hotel.bars[].code. Pattern: ^[A-Za-z][A-Za-z0-9]{2,7}$.  |

## Details

This API retrieves detailed information for a specific restaurant or bar within a Sofitel hotel property. It returns venue descriptions, cuisine types, operating hours by day, chef highlights, reservation links, and third-party menu widget URLs. Requests require the hotel identifier (`rid`) and the specific venue code (`outlet_code`).

### Use cases

- Displaying up-to-date operating hours and meal service windows for hotel dining venues.
- Embedding external reservation links and menu widget URLs directly into travel itinerary apps.
- Populating culinary guides with chef bios, cuisine categories, and restaurant descriptions.
- Checking seasonal closure notices to alert guests about temporarily unavailable hotel outlets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sofitel-accor/hotel-restaurant" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"outlet_code": "R002", "rid": "1295"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Locale. |
| `outlet_code` | string | Yes | R002 (restaurant) or B001 (bar) from hotel.restaurants[].code / hotel.bars[].code. Pattern: ^[A-Za-z][A-Za-z0-9]{2,7}$. |
| `rid` | string | Yes | Pattern: ^[A-Za-z0-9]{3,6}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "15, rue Boissy d'Anglas, 75008, PARIS, France",
  "booking_url": "https://restaurantsandbars.accor.com/en/restaurant/1295_R002?book",
  "chef": "Chef Julien Goriot",
  "closure_notice": null,
  "cuisine": "French",
  "description": "Nestled in the elegant setting of a historic hôtel particulier, Maison Blossom is a celebration of traditional French cuisine and the Parisian art de vivre. ...",
  "features": [
    "French"
  ],
  "headline": "Traditional French Cuisine",
  "highlights": [
    {
      "description": "The French Art of Dining Born in Paris, Julien Goriot creates generous, flavorful and vibrant French cuisine. As Executive Chef of Sofitel Paris Le Faubourg ...",
      "title": "Chef Julien Goriot"
    }
  ],
  "hotel_name": "Sofitel Paris Le Faubourg",
  "hotel_url": "https://sofitel.accor.com/en/hotels/1295.html",
  "locale": "en",
  "menu_widget_url": "https://www.menumodo.com/app.php/menumodo_widget/get/1?client_outlet_id=1295_R002&lang=en&designID=sof-new",
  "name": "Maison Blossom",
  "observed_at_ms": 1798437965534,
  "opening_hours": [
    {
      "closed": false,
      "day": "Monday",
      "ranges": [
        "12:00 PM - 02:30 PM"
      ],
      "text": "12:00 PM - 02:30 PM | 07:00 PM - 09:30 PM"
    }
  ],
  "outlet_code": "R002",
  "outlet_type": "restaurant",
  "rid": "1295",
  "url": "https://sofitel.accor.com/en/hotels/1295/R002.restaurant.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The official display name of the restaurant or bar. |
| `outlet_type` | The venue category, such as 'restaurant' or 'bar'. |
| `cuisine` | The primary cuisine style or culinary specialty served at the venue. |
| `booking_url` | Direct URL to the Accor reservation engine for booking a table at this outlet. |
| `menu_widget_url` | URL pointing to the third-party MenuModo widget hosting the outlet's menu. |
| `closure_notice` | Text notice explaining temporary or seasonal closures, or null if open normally. |
| `opening_hours[].day` | Day of the week for the specified schedule entry. |
| `opening_hours[].ranges[]` | Array of operating time windows in 12-hour format with AM/PM indicators. |
| `highlights[].title` | Title of a featured highlight, such as the executive chef name or a special dining feature. |

### Notes

- The `outlet_code` parameter typically follows an `R00n` format for restaurants or `B00n` for bars, which can be retrieved from the [sofitel-accor/hotel](hotel.md) API.
- Food and drink menus are hosted externally on menumodo.com; raw menu items are not parsed directly in this response and must be viewed using `menu_widget_url`.
- The `rid` parameter requires a 3 to 6 character alphanumeric hotel identifier matching pattern `^[A-Za-z0-9]{3,6}$`.
- Data comes from Sofitel Hotels & Resorts (Accor) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sofitel-accor/hotel-restaurant.json`](../../../catalog/models/sofitel-accor/hotel-restaurant.json) · Store page: https://www.sandbase.ai/model/sofitel-accor/hotel-restaurant
