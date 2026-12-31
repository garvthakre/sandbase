# Funda Property Details API: pricing, parameters and code examples

`funda-nl/get-listing` · data API · Funda · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/funda.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=funda-nl%2Fget-listing#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When the user pastes a funda.nl listing link, or after search_listings, to read everything Funda posts about one home.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=funda-nl%2Fget-listing#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=funda-nl%2Fget-listing#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "funda-nl/get-listing", "id": "43117443"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('funda-nl/get-listing', {'id': '43117443'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("funda-nl/get-listing", {
  "id": "43117443"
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
	result, err := c.Run(ctx, "funda-nl/get-listing", sandbase.Params{
		"id": "43117443",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/funda-nl/get-listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Listing id, the number at the end of a funda.nl detail URL (e.g. 43117443). Pattern: ^\s*[0-9]{5,10}\s*$.  |
| `url` | string |  | A funda.nl listing URL: /detail/koop/<city>/<slug>/<id>/, /detail/huur/..., or the older /koop/<city>/huis-<id>-<street>/ form.  |

## Details

This API retrieves full property listing details from Funda by listing ID or web URL. It returns comprehensive property metadata including price, status, address, dimensions, energy ratings, photos, description, and structured feature sections. Use it to pull complete information on a single home after obtaining IDs from search results.

### Use cases

- Displaying comprehensive property detail views when users paste a funda.nl URL.
- Fetching full specifications, dimensions, and descriptions for listings found via search.
- Tracking transaction status changes, time on market, and historical listing data for real estate analysis.
- Extracting image URLs and floor plan availability for property evaluation pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/funda-nl/get-listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "43117443"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Listing id, the number at the end of a funda.nl detail URL (e.g. 43117443). Pattern: ^\s*[0-9]{5,10}\s*$. |
| `url` | string | No | A funda.nl listing URL: /detail/koop/<city>/<slug>/<id>/, /detail/huur/..., or the older /koop/<city>/huis-<id>-<street>/ form. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "Luttenberg",
    "country": "Nederland",
    "house_number": "13",
    "house_number_extension": null,
    "neighbourhood": "Luttenberg Kern",
    "postal_code": "8105BG",
    "province": "Overijssel",
    "title": "Reehorst 13"
  },
  "bedrooms": 5,
  "broker_id": 16122,
  "characteristics": [
    {
      "items": [
        {
          "label": "Laatste vraagprijs",
          "value": "€ 695.000 kosten koper"
        }
      ],
      "section": "overdracht",
      "title": "Overdracht"
    }
  ],
  "construction_type": "existing_construction",
  "coordinates": {
    "lat": 52.40826,
    "lng": 6.3642006
  },
  "description": "Instapklare woning met 2 badkamers en 5 slaapkamers, perfect onderhouden en levensloopbestendig!\n\nAan een nagenoeg verkeersvrije doodlopende straat, uitmonde...",
  "energy_label": "B",
  "floor_plan_count": 0,
  "global_id": 7762080,
  "id": "43117443",
  "is_sold_or_rented": true,
  "living_area_m2": 212,
  "object_type": "house",
  "observed_at_ms": 1798442339139,
  "offering_type": "buy",
  "photos": [
    "https://cloud.funda.nl/valentina_media/219/251/147.jpg"
  ],
  "plot_area_m2": 620,
  "price": {
    "amount": 695000,
    "display": "€ 695.000 k.k.",
    "is_auction": false
  },
  "project": null,
  "published_at": "2025-10-17T00:00:00",
  "sales_history": [
    {
      "label": "Aangeboden sinds",
      "value": "17 oktober 2025"
    }
  ],
  "saves": 57,
  "source_url": "https://listing-detail-page.funda.io/api/v4/listing/object/nl/tinyId/43117443",
  "status": "sold",
  "url": "https://www.funda.nl/detail/koop/verkocht/luttenberg/huis-reehorst-13/43117443/",
  "video_count": 0,
  "views": 6957
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric listing identifier as a string, matching the ID from the Funda URL. |
| `address.postal_code` | Dutch postal code of the property without spaces (e.g., '8105BG'). |
| `price.amount` | Asking price or final recorded listing price in euros as an integer. |
| `status` | Current availability status of the property, such as 'sold' or 'available'. |
| `living_area_m2` | Usable living space of the property measured in square meters. |
| `characteristics[].items[].value` | Raw text value for a specific property attribute within a labeled section. |
| `coordinates.lat` | Latitude of the property location as a decimal number. |
| `photos[]` | Direct URLs pointing to high-resolution property photos hosted on Funda's CDN. |
| `sales_history[].value` | Timeline descriptions for events such as listing date, sale date, or time on market. |

### Notes

- Accepts either an `id` string containing 5 to 10 digits or a full Funda listing `url`.
- To find property IDs across an area or filter by criteria, first query [funda-nl/search-listings](search-listings.md).
- Properties that are no longer active retain their last known listing details, marked with `is_sold_or_rented: true`.
- Data comes from Funda and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/funda-nl/get-listing.json`](../../../catalog/models/funda-nl/get-listing.json) · Store page: https://www.sandbase.ai/model/funda-nl/get-listing
