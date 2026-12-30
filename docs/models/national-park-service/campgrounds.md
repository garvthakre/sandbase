# National Park Service Campgrounds API: pricing, parameters and code examples

`national-park-service/campgrounds` · data API · National Park Service · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-park-service.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=national-park-service%2Fcampgrounds#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

NPS campgrounds in a park or state: site counts (reservable and first-come), amenities, fees, reservation info and URL, accessibility, operating hours and coordinates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Fcampgrounds#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Fcampgrounds#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "national-park-service/campgrounds"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('national-park-service/campgrounds', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("national-park-service/campgrounds", {});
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
	result, err := c.Run(ctx, "national-park-service/campgrounds", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/national-park-service/campgrounds` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Free-text search term, e.g. waterfall.  |
| `limit` | number |  | Results per page, 1 to 50. Default 10.  |
| `start` | number |  | Zero-based offset of the first result, for paging.  |
| `parkCode` | string |  | Comma-separated NPS park codes, e.g. yose or yose,grca. Find a code with parks/search.  |
| `stateCode` | string |  | Comma-separated two-letter US state codes, e.g. CA or UT,AZ.  |

## Details

This API returns campground profiles across National Park Service properties, detailing site inventory, amenities, operational hours, accessibility regulations, and fees. Requests can be filtered using park codes, state codes, or free-text search queries. All parameters are optional, returning a paginated list of campgrounds when left empty.

### Use cases

- Locate all designated campgrounds and primitive camping areas within a specific national park.
- Filter campgrounds across a state to identify sites accommodating RVs and vehicle trailers.
- Check fee schedules, vehicle limits, and payment methods across park campsites.
- Determine whether a campground requires advance reservations or operates on a first-come, first-served basis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/national-park-service/campgrounds" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `parkCode` | string | No | Comma-separated NPS park codes, e.g. yose or yose,grca. Find a code with parks/search. |
| `stateCode` | string | No | Comma-separated two-letter US state codes, e.g. CA or UT,AZ. |
| `q` | string | No | Free-text search term, e.g. waterfall. |
| `limit` | number | No | Results per page, 1 to 50. Default 10. |
| `start` | number | No | Zero-based offset of the first result, for paging. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "limit": 50,
  "results": [
    {
      "accessibility": {
        "accessRoads": [
          "Unpaved Roads - All vehicles OK in good weather"
        ],
        "adaInfo": "Bird Island Basin Campground does not have any designated accessible campsites. All sites are flat and gravel covered. Visitors have the choice to pull their...",
        "additionalInfo": "The Park Store sells bags of ice, snacks, sunscreen, bug spray and other toiletries at the visitor center daily, 9 am to 5 pm. There is a fresh water fill st...",
        "cellPhoneInfo": "Do not expect cellular reception however there are limited areas where it might be available.",
        "classifications": [
          "Primitive Camping Areas"
        ],
        "fireStovePolicy": "There are no charcoal grills or campfire rings. Wood burning fires are not allowed. You are permitted to use a personal propane or gas grill that can be shut...",
        "internetInfo": "None available",
        "rvAllowed": "1",
        "rvInfo": "Bird Island Basin has 34 primitive designated sites for RV or tent camping plus and an additional tent camping area.",
        "rvMaxLength": "45",
        "trailerAllowed": "1",
        "trailerMaxLength": "0",
        "wheelchairAccess": "See the ADA Information for campground and site descriptions. Vault toilets at both ends of the campground and day use area are accessible via a ramp but the..."
      },
      "addresses": [
        {
          "city": "Corpus Christi",
          "countryCode": "US",
          "line1": "Padre Island National Seashore",
          "line2": "20420 Park Road 22",
          "line3": "",
          "postalCode": "78418",
          "provinceTerritoryCode": "",
          "stateCode": "TX",
          "type": "Physical"
        }
      ],
      "amenities": {
        "amphitheater": "No",
        "campStore": "No",
        "cellPhoneReception": "No",
        "dumpStation": "No",
        "firewoodForSale": "No",
        "foodStorageLockers": "No",
        "iceAvailableForSale": "No",
        "internetConnectivity": "No",
        "laundry": "No",
        "potableWater": [
          "No water"
        ],
        "showers": [
          "None"
        ],
        "staffOrVolunteerHostOnsite": "Yes - seasonal",
        "toilets": [
          "Vault Toilets - year round"
        ],
        "trashRecyclingCollection": "Yes - year round"
      },
      "audioDescription": "Turn right from the main park road at the Bird Island Basin sign. From there, the first right turn goes to the boat dock but do not turn, stay on the paved r...",
      "campsites": {
        "electricalHookups": "0",
        "group": "0",
        "horse": "0",
        "other": "0",
        "rvOnly": "0",
        "tentOnly": "10",
        "totalSites": "34",
        "walkBoatTo": "0"
      },
      "contacts": {
        "emailAddresses": [
          {
            "description": "",
            "emailAddress": "pais_visitor_center@nps.gov"
          }
        ],
        "phoneNumbers": [
          {
            "description": "",
            "extension": "",
            "phoneNumber": "3619498068",
            "type": "Voice"
          }
        ]
      },
      "description": "Bird Island Basin lies along Laguna Madre with easy access for fishing, birding, windsurfing, and kayaking. There are 35 RV and tent sites and 10 additional ...",
      "directionsOverview": "From the park entrance station, travel south on Park Road 22 for 0.8 miles (1.2 km). Turn right on Bird Island Basin Road. Travel 1.4 miles (2.2 km) to the c...",
      "directionsUrl": "http://www.nps.gov/pais/planyourvisit/directions.htm",
      "fees": [
        {
          "cost": "8.00",
          "description": "In addition to the park entrance fee, a nightly campground fee is required and is paid in the campground at the kiosk. All sites are limited to 2 vehicles, 2...",
          "title": "Standard Tent or RV Site"
        }
      ],
      "geometryPoiId": "",
      "id": "C4CB1781-C59F-4065-AFE3-F7A327B075A2",
      "images": [
        {
          "altText": "Three converted school buses are parked in a row at the campground.",
          "caption": "Converted school buses are parked at Bird Island Basin Campgound.",
          "credit": "NPS photo",
          "crops": [],
          "title": "Converted Schoolies parked at BIB CG",
          "url": "https://www.nps.gov/common/uploads/structured_data/3BB84171-95A1-7F40-EF558F390842E8F6.jpg"
        }
      ],
      "isPassportStampLocation": "0",
      "lastIndexedDate": "",
      "latLong": "{lat:27.466794, lng:-97.313693}",
      "latitude": "27.466794",
      "longitude": "-97.313693",
      "multimedia": [],
      "name": "Bird Island Basin Campground",
      "numberOfSitesFirstComeFirstServe": "34",
      "numberOfSitesReservable": "0",
      "operatingHours": [
        {
          "description": "Bird Island Basin Campground is open year-round, first-come, first-served. Check-in time is 1 pm, check-out time is 12 pm. Quiet hours are from 10 pm to 6 am.",
          "exceptions": [],
          "name": "Bird Island Basin Campground",
          "standardHours": {
            "friday": "All Day",
            "monday": "All Day",
            "saturday": "All Day",
            "sunday": "All Day",
            "thursday": "All Day",
            "tuesday": "All Day",
            "wednesday": "All Day"
          }
        }
      ],
      "parkCode": "pais",
      "passportStampImages": [],
      "passportStampLocationDescription": "",
      "regulationsOverview": "Camping is by permit only in designated areas. No camping is allowed in dunes, grasslands, or mudflats. Place all trash in the designated bin near the day us...",
      "regulationsurl": "",
      "relevanceScore": 1,
      "reservationInfo": "Reservations are not accepted. All sites are first-come, first-served.",
      "reservationUrl": "",
      "url": "https://www.nps.gov/pais/planyourvisit/bird-island-basin-campground.htm",
      "weatherOverview": "Year-round, wind speed ranges from 5-25 miles per hour. Relative humidity seldom drops below 70%, especially in summer. Padre Island has long, hot summers an..."
    }
  ],
  "start": 0,
  "total": 665
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].name` | The official name of the campground. |
| `results[].parkCode` | The four-letter alphanumeric identifier for the national park containing the campground. |
| `results[].numberOfSitesFirstComeFirstServe` | The count of campsites operating on a walk-up, first-come, first-served basis, returned as a numeric string. |
| `results[].numberOfSitesReservable` | The count of campsites that accept advance bookings, returned as a numeric string. |
| `results[].campsites.totalSites` | The total capacity of campsites available at the location, returned as a string. |
| `results[].fees[].cost` | The cost of the camping fee in USD, formatted as a string with two decimal places. |
| `results[].accessibility.rvAllowed` | Indicates whether recreational vehicles are allowed, where "1" is permitted and "0" is prohibited. |
| `results[].amenities.potableWater` | A list of descriptions indicating drinking water availability and service seasonality. |
| `results[].latitude` | The decimal latitude coordinate for the campground entrance or main area. |
| `results[].reservationUrl` | The external URL for booking campsites, or an empty string if reservations are not offered. |

### Notes

- Use comma-separated four-letter codes for `parkCode` (discoverable via [national-park-service/search](search.md)) or two-letter state abbreviations for `stateCode`.
- Pagination is configured using `start` as a zero-based offset and `limit` to set page size between 1 and 50 (defaults to 10).
- Numeric values like site totals, hookup counts, and fee amounts are returned as string data types rather than numbers.
- This endpoint provides static campground policies and site characteristics; it does not return real-time campsite availability or vacancy.
- Data comes from National Park Service and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/national-park-service/campgrounds.json`](../../../catalog/models/national-park-service/campgrounds.json) · Store page: https://www.sandbase.ai/model/national-park-service/campgrounds
