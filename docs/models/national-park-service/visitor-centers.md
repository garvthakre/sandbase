# National Park Service Visitor Centers API: pricing, parameters and code examples

`national-park-service/visitor-centers` · data API · National Park Service · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-park-service.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=national-park-service%2Fvisitor-centers#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

NPS visitor centers in a park or state: hours, amenities, address, contacts, directions and coordinates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Fvisitor-centers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Fvisitor-centers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "national-park-service/visitor-centers", "parkCode": "alpo"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('national-park-service/visitor-centers', {'parkCode': 'alpo'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("national-park-service/visitor-centers", {
  "parkCode": "alpo"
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
	result, err := c.Run(ctx, "national-park-service/visitor-centers", sandbase.Params{
		"parkCode": "alpo",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/national-park-service/visitor-centers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Free-text search term, e.g. waterfall.  |
| `limit` | number |  | Results per page, 1 to 50. Default 10.  |
| `start` | number |  | Zero-based offset of the first result, for paging.  |
| `parkCode` | string |  | Comma-separated NPS park codes, e.g. yose or yose,grca. Find a code with parks/search.  |
| `stateCode` | string |  | Comma-separated two-letter US state codes, e.g. CA or UT,AZ.  |

## Details

This API returns information about National Park Service visitor centers, including street addresses, geographic coordinates, standard operating hours, and onsite amenities. Requests can be filtered by park codes, two-letter state codes, or keyword search terms. It also provides information on available services, such as National Park Passport cancellation stamp locations and orientation facilities.

### Use cases

- Display open hours, holiday exceptions, and seasonal closures for park visitor centers.
- Map visitor center locations and obtain driving coordinates for trip planning applications.
- Identify visitor centers that offer National Park Passport cancellation stamps.
- Show lists of available onsite amenities and accessibility accommodations for park visitors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/national-park-service/visitor-centers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"parkCode": "alpo"}'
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
      "addresses": [
        {
          "city": "Gallitzin",
          "countryCode": "US",
          "line1": "",
          "line2": "",
          "line3": "",
          "postalCode": "16641",
          "provinceTerritoryCode": "",
          "stateCode": "PA",
          "type": "Physical"
        }
      ],
      "amenities": [
        "Accessible Rooms"
      ],
      "audioDescription": "",
      "contacts": {
        "emailAddresses": [],
        "phoneNumbers": []
      },
      "description": "Located immediately off of US Route 22 at the Gallitzin Exit, this is the best place to start your tour. The Visitor Center has a 20-minute orientation movie...",
      "directionsInfo": "",
      "directionsUrl": "",
      "geometryPoiId": "F2EECD5E-345C-58C6-8901-7679B38CEEE9",
      "id": "05136139-860B-4224-A507-5D92BF087459",
      "images": [
        {
          "altText": "A model of a canal boat inside the Visitor Center building.",
          "caption": "A canal boat model inside the Visitor Center.",
          "credit": "NPS",
          "crops": [],
          "title": "A canal boat model inside the Visitor Center.",
          "url": "https://www.nps.gov/common/uploads/structured_data/BA00CDBA-FBF6-7221-6CEA67D1042A3B3F.jpg"
        }
      ],
      "isPassportStampLocation": "1",
      "lastIndexedDate": "",
      "latLong": "{lat:40.4573503091, lng:-78.5492999662}",
      "latitude": "40.4573503091",
      "longitude": "-78.5492999662",
      "multimedia": [],
      "name": "Summit Level Visitor Center",
      "operatingHours": [
        {
          "description": "The Visitor Center, Engine House No. 6 Exhibit Shelter and the Lemon House are closed on Wednesdays and Thursdays. Buildings are open Fridays through Tuesday...",
          "exceptions": [
            {
              "endDate": "2027-11-26",
              "exceptionHours": {
                "thursday": "Closed"
              },
              "name": "Thanksgiving Day Closure",
              "startDate": "2027-11-26"
            }
          ],
          "name": "Summit Level Visitor Center",
          "standardHours": {
            "friday": "9:00AM - 5:00PM",
            "monday": "9:00AM - 5:00PM",
            "saturday": "9:00AM - 5:00PM",
            "sunday": "9:00AM - 5:00PM",
            "thursday": "Closed",
            "tuesday": "9:00AM - 5:00PM",
            "wednesday": "Closed"
          }
        }
      ],
      "parkCode": "alpo",
      "passportStampImages": [
        {
          "altText": "Stamp",
          "caption": "",
          "credit": "",
          "crops": [
            {
              "aspectRatio": 1,
              "url": "https://www.nps.gov/common/uploads/passport_stamps/primary/2D554070-F332-70E1-9B5CA2334F47AB7E.jpg"
            }
          ],
          "description": "",
          "title": "Regional stamp",
          "url": "https://www.nps.gov/common/uploads/passport_stamps/2D554070-F332-70E1-9B5CA2334F47AB7E.jpg"
        }
      ],
      "passportStampLocationDescription": "",
      "relevanceScore": 1,
      "url": "http://www.nps.gov/alpo/planyourvisit/things2do.htm"
    }
  ],
  "start": 0,
  "total": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of visitor centers matching the search criteria across all pages. |
| `results[].name` | The official name of the visitor center. |
| `results[].parkCode` | The four-letter National Park Service code for the park where the center is located. |
| `results[].description` | A text description of the visitor center, its exhibits, and available orientation resources. |
| `results[].amenities[]` | Onsite facilities and accessibility features, such as accessible restrooms or amphitheaters. |
| `results[].addresses[].postalCode` | The postal ZIP code for the visitor center address. |
| `results[].latitude` | The latitude coordinate of the visitor center, formatted as a decimal string. |
| `results[].longitude` | The longitude coordinate of the visitor center, formatted as a decimal string. |
| `results[].operatingHours[].standardHours` | An object containing regular opening and closing times for each day of the week. |
| `results[].isPassportStampLocation` | String flag indicating if the location distributes National Park Passport cancellation stamps ('1' if true). |

### Notes

- Pagination is controlled using the `start` offset and `limit` parameters, where `limit` accepts an integer between 1 and 50.
- The `parkCode` and `stateCode` parameters accept multiple comma-separated values (for example, `yose,grca` or `CA,NV`). You can identify valid park codes using the [national-park-service/search](search.md) endpoint.
- Location coordinates are provided both as individual `latitude` and `longitude` decimal strings and combined inside the `latLong` string field.
- Data comes from National Park Service and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/national-park-service/visitor-centers.json`](../../../catalog/models/national-park-service/visitor-centers.json) · Store page: https://www.sandbase.ai/model/national-park-service/visitor-centers
