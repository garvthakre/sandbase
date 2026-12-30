# StreetEasy Building API: pricing, parameters and code examples

`streeteasy/building` · data API · StreetEasy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/streeteasy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=streeteasy%2Fbuilding#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who manages a NYC building, its leasing office, and which rental units are available there now.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=streeteasy%2Fbuilding#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=streeteasy%2Fbuilding#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "streeteasy/building", "building": "the-eugene"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('streeteasy/building', {'building': 'the-eugene'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("streeteasy/building", {
  "building": "the-eugene"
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
	result, err := c.Run(ctx, "streeteasy/building", sandbase.Params{
		"building": "the-eugene",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/streeteasy/building` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A building or unit URL. Pattern: ^https?://(www\.)?streeteasy\.com/building/.  |
| `building` | string |  | Building slug (the-eugene, 440-west-34-street-new_york) or numeric building id.  |

## Details

This API retrieves building profile data from StreetEasy, including physical characteristics, property management and leasing contacts, policies, and active rental listings. It accepts a building slug, numeric building ID, or a full StreetEasy building or unit URL.

### Use cases

- Look up property management and leasing office contact information for a residential building.
- Track currently available rental units, listing brokerages, and asking rents within a specific property.
- Verify NYC municipal identifiers such as the Building Identification Number (BIN) and community district.
- Analyze rental pricing ranges and inventory distribution broken down by bedroom count.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/streeteasy/building" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"building": "the-eugene"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `building` | string | No | Building slug (the-eugene, 440-west-34-street-new_york) or numeric building id. |
| `url` | string | No | A building or unit URL. Pattern: ^https?://(www\.)?streeteasy\.com/building/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "amenities": [
    "BIKE_ROOM"
  ],
  "architect": "SLCE Architects, LLP",
  "area": {
    "id": 146,
    "name": "Hudson Yards",
    "slug": "hudson-yards"
  },
  "available_unit_count": 13,
  "available_units": [
    {
      "available_at": "2027-03-11",
      "beds": 1,
      "full_baths": 1,
      "half_baths": 0,
      "listed_by": "LyvWell Apartments NYC",
      "listing_id": "5227272",
      "net_effective_rent": null,
      "no_fee": false,
      "price": 6675,
      "sqft": 694,
      "status": "ACTIVE",
      "unit": "#36H",
      "url": "https://streeteasy.com/building/the-eugene/036h"
    }
  ],
  "building_id": "11373",
  "city": "NEW YORK",
  "currency": "USD",
  "developer": "LyvWell Apartments",
  "floors": 62,
  "latitude": 40.7523,
  "leasing_office": {
    "address": "435 West 31st Street, New York, NY 10001",
    "hours": "Monday–Friday: 9:00 AM–6:00 PM Saturday–Sunday: 10:00 AM–5:00 PM",
    "name": "LyvWell Apartments",
    "phone": "+18446209356"
  },
  "longitude": -73.9984,
  "management_company": "LyvWell Apartments NYC",
  "manager": "LyvWell Apartments",
  "marketing_team": "LyvWell Apartments",
  "name": "The Eugene",
  "nyc": {
    "bin": 1012840,
    "building_class": "D6",
    "building_class_description": "Elevator Apartments, Fireproof - with Stores",
    "community_district": 104,
    "council_district": 3,
    "police_precinct": 10
  },
  "observed_at_ms": 1798442102843,
  "owner": null,
  "policies": [
    "PETS_ALLOWED"
  ],
  "rental_availability": [
    {
      "available_count": 6,
      "bedrooms": "0",
      "max_price": 6860,
      "min_price": 4445,
      "unavailable_count": 189
    }
  ],
  "residential_units": 844,
  "sales_office": null,
  "slug": "the-eugene",
  "state": "NY",
  "status": "COMPLETED",
  "street": "435 West 31st Street",
  "type": "RENTAL",
  "url": "https://streeteasy.com/building/the-eugene",
  "website": "http://www.theeugenenyc.com/?utm_source=street-easy&utm_medium=ils",
  "year_built": 2017,
  "zip_code": "10001"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `building_id` | StreetEasy's unique internal identifier for the building. |
| `nyc.bin` | The NYC Department of Buildings Building Identification Number (BIN). |
| `leasing_office.phone` | Contact telephone number for the on-site leasing office in E.164 format. |
| `rental_availability[].min_price` | The lowest current rental price in USD for units with the specified bedroom count. |
| `available_units[].listing_id` | Unique StreetEasy identifier for the active rental listing. |
| `available_units[].available_at` | Expected move-in or availability date for the unit formatted as YYYY-MM-DD. |
| `available_units[].price` | Monthly asking rent for the unit in USD. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the building record was retrieved. |

### Notes

- You can query using either the `building` parameter (slug or numeric ID) or the `url` parameter (a valid `streeteasy.com/building/` URL, including individual unit URLs).
- To look up individual unit details beyond this summary, use [streeteasy/rental-listing](rental-listing.md).
- Contact fields such as `owner` or `sales_office` return `null` if the building is strictly a rental property or if the data is unpublished.
- Data comes from StreetEasy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/streeteasy/building.json`](../../../catalog/models/streeteasy/building.json) · Store page: https://www.sandbase.ai/model/streeteasy/building
