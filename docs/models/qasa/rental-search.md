# Qasa Swedish rentals Rental Search API: pricing, parameters and code examples

`qasa/rental-search` · data API · Qasa Swedish rentals · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/qasa-swedish-rentals.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=qasa%2Frental-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Swedish rental listings by city, SEK monthly cost, rooms, furnishing, pets and contract type; paginated results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=qasa%2Frental-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=qasa%2Frental-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "qasa/rental-search", "city": "Stockholm"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('qasa/rental-search', {'city': 'Stockholm'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("qasa/rental-search", {
  "city": "Stockholm"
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
	result, err := c.Run(ctx, "qasa/rental-search", sandbase.Params{
		"city": "Stockholm",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/qasa/rental-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string | yes | City.  |
| `page` | number |  | Page.  |
| `limit` | number |  | Limit.  |
| `firsthand` | boolean |  | Firsthand.  |
| `furnished` | boolean |  | Furnished.  |
| `min_rooms` | number |  | Minimum whole room count; the source filter accepts integers only.  |
| `pets_allowed` | boolean |  | Pets allowed.  |
| `student_home` | boolean |  | Student home.  |
| `max_monthly_cost` | number |  | Max monthly cost.  |

## Details

This API returns paginated rental property listings in Sweden matched against specified search filters. It accepts parameters such as city name, maximum monthly cost in SEK, minimum room count, furnishing status, and pet or student housing flags. Responses contain summary listing details, pricing breakdowns, geographic coordinates, and move-in timelines.

### Use cases

- Search for furnished rental apartments in Stockholm below a defined monthly budget.
- Filter for pet-friendly or wheelchair-accessible homes across specific Swedish municipalities.
- Monitor first-hand rental contracts to identify direct-to-landlord leasing opportunities.
- Track historical and current average rental costs per square meter across Swedish localities.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/qasa/rental-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city": "Stockholm"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `city` | string | Yes | City. |
| `firsthand` | boolean | No | Firsthand. |
| `furnished` | boolean | No | Furnished. |
| `limit` | number | No | Limit. |
| `max_monthly_cost` | number | No | Max monthly cost. |
| `min_rooms` | number | No | Minimum whole room count; the source filter accepts integers only. |
| `page` | number | No | Page. |
| `pets_allowed` | boolean | No | Pets allowed. |
| `student_home` | boolean | No | Student home. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "has_next_page": true,
  "next_request": {
    "city": "Stockholm",
    "firsthand": null,
    "furnished": null,
    "limit": 20,
    "max_monthly_cost": null,
    "min_rooms": null,
    "page": 2,
    "pets_allowed": null,
    "student_home": null
  },
  "observed_at_ms": 1798473111564,
  "page": 1,
  "records": [
    {
      "bedroomCount": 3,
      "blockListing": false,
      "currency": "SEK",
      "endDate": null,
      "firstHand": false,
      "furnished": true,
      "homeType": "apartment",
      "id": "1535188",
      "location": {
        "countryCode": "SE",
        "id": 3705160,
        "locality": "Farsta",
        "point": {
          "lat": 59.245,
          "lon": 18.091
        },
        "route": "Farstavägen",
        "streetNumber": null
      },
      "monthlyCost": 18011,
      "petsAllowed": true,
      "publishedAt": "2026-12-28T15:19:14Z",
      "rent": 17000,
      "roomCount": 4,
      "source_url": "https://qasa.com/se/en/home/1535188",
      "squareMeters": 85,
      "startDate": "2027-02-01T00:00:00+00:00",
      "studentHome": false,
      "tenantBaseFee": 1011,
      "wheelchairAccessible": true
    }
  ],
  "source_url": "https://qasa.com/se/en/find-home?searchAreas=Stockholm~~se&page=1",
  "total_count": 1513
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of rental listings matching the search query. |
| `has_next_page` | Boolean indicator showing if more result pages are available. |
| `records[].id` | Unique string identifier for the individual rental listing. |
| `records[].monthlyCost` | Total monthly cost charged to the tenant in SEK, including rent and service fees. |
| `records[].rent` | Base monthly rent in SEK, excluding platform fees. |
| `records[].roomCount` | Total number of rooms in the property. |
| `records[].squareMeters` | Living area of the home measured in square meters. |
| `records[].firstHand` | Boolean indicating whether the property is offered as a first-hand contract. |
| `records[].location.point.lat` | Latitude of the listing location in decimal degrees. |
| `records[].startDate` | Earliest move-in availability formatted as an ISO 8601 timestamp. |

### Notes

- Pagination is controlled using the `page` and `limit` parameters; when `has_next_page` is true, the `next_request` object contains the parameters to request the subsequent page.
- The `min_rooms` parameter only accepts integer values for filtering whole rooms.
- Pass a listing's `records[].id` to [qasa/rental-listing](rental-listing.md) to retrieve comprehensive details for that property.
- Data comes from Qasa Swedish rentals and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/qasa/rental-search.json`](../../../catalog/models/qasa/rental-search.json) · Store page: https://www.sandbase.ai/model/qasa/rental-search
