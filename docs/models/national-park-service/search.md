# National Park Service Search API: pricing, parameters and code examples

`national-park-service/search` · data API · National Park Service · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-park-service.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=national-park-service%2Fsearch#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find US National Park Service sites by park code, state or keyword: description, coordinates, activities, entrance fees and passes, operating hours, contacts, directions and weather.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "national-park-service/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('national-park-service/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("national-park-service/search", {});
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
	result, err := c.Run(ctx, "national-park-service/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/national-park-service/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Free-text search term, e.g. waterfall.  |
| `limit` | number |  | Results per page, 1 to 50. Default 10.  |
| `start` | number |  | Zero-based offset of the first result, for paging.  |
| `parkCode` | string |  | Comma-separated NPS park codes, e.g. yose or yose,grca. Find a code with parks/search.  |
| `stateCode` | string |  | Comma-separated two-letter US state codes, e.g. CA or UT,AZ.  |

## Details

Returns profile information for US National Park Service parks and historical sites, including descriptions, geographical coordinates, contact details, operating schedules, and fee structures. Queries can filter by alphanumeric park codes, two-letter state abbreviations, or free-text keywords. Each returned site contains a unique park code used across other NPS endpoints.

### Use cases

- Look up standard entry fees and passes required for visitor vehicles at specific parks.
- Retrieve operating hours and scheduled holiday closures for visitor facilities and park grounds.
- Fetch geographic latitude and longitude coordinates to plot national parks on an interactive map.
- Discover the unique alphanumeric parkCode identifiers required by downstream NPS APIs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/national-park-service/search" \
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
      "activities": [
        {
          "id": "13A57703-BB1A-41A2-94B8-53B692EB7238",
          "name": "Astronomy"
        }
      ],
      "addresses": [
        {
          "city": "Hodgenville",
          "countryCode": "US",
          "line1": "2995 Lincoln Farm Road",
          "line2": "",
          "line3": "",
          "postalCode": "42748",
          "provinceTerritoryCode": "",
          "stateCode": "KY",
          "type": "Physical"
        }
      ],
      "contacts": {
        "emailAddresses": [
          {
            "description": "",
            "emailAddress": "ABLI_Administration@nps.gov"
          }
        ],
        "phoneNumbers": [
          {
            "description": "",
            "extension": "",
            "phoneNumber": "2703583137",
            "type": "Voice"
          }
        ]
      },
      "description": "For over a century people from around the world have come to rural Central Kentucky to honor the humble beginnings of our 16th president, Abraham Lincoln. Hi...",
      "designation": "National Historical Park",
      "directionsInfo": "The Birthplace Unit of the park is located approximately 2 miles south of the town of Hodgenville on U.S. Highway 31E South. The Boyhood Home Unit at Knob Cr...",
      "directionsUrl": "http://www.nps.gov/abli/planyourvisit/directions.htm",
      "entranceFees": [],
      "entrancePasses": [],
      "featuredHours": [
        {
          "description": "The Visitor Center at the Birthplace Unit is open 9:00 am - 5:00 pm eastern time.",
          "exceptions": [
            {
              "endDate": "2027-11-26",
              "exceptionHours": {},
              "name": "Thanksgiving Day",
              "startDate": "2027-11-26"
            }
          ],
          "name": "Visitor Center",
          "standardHours": {
            "friday": "9:00AM - 5:00PM",
            "monday": "9:00AM - 5:00PM",
            "saturday": "9:00AM - 5:00PM",
            "sunday": "9:00AM - 5:00PM",
            "thursday": "9:00AM - 5:00PM",
            "tuesday": "9:00AM - 5:00PM",
            "wednesday": "9:00AM - 5:00PM"
          }
        }
      ],
      "fees": [],
      "fullName": "Abraham Lincoln Birthplace National Historical Park",
      "id": "77E0D7F0-1942-494A-ACE2-9004D2BDC59E",
      "images": [
        {
          "altText": "The first memorial erected to honor Abraham Lincoln",
          "caption": "The Memorial Building constructed on the traditional site of the birth of Abraham Lincoln.",
          "credit": "NPS Photo",
          "title": "The Memorial Building",
          "url": "https://www.nps.gov/common/uploads/structured_data/3C861263-1DD8-B71B-0B71EF9B95F9644F.jpg"
        }
      ],
      "latLong": "lat:37.5858662, long:-85.67330523",
      "latitude": "37.5858662",
      "longitude": "-85.67330523",
      "multimedia": [],
      "name": "Abraham Lincoln Birthplace",
      "operatingHours": [
        {
          "description": "Memorial Building:\nopen 9:00 am - 4:30 pm eastern time.\n\nBirthplace Unit Visitor Center and Grounds: \nopen 9:00 am - 5:00 pm eastern time.",
          "exceptions": [
            {
              "endDate": "2027-11-26",
              "exceptionHours": {},
              "name": "Park is Closed",
              "startDate": "2027-11-26"
            }
          ],
          "name": "Birthplace Unit",
          "standardHours": {
            "friday": "9:00AM - 5:00PM",
            "monday": "9:00AM - 5:00PM",
            "saturday": "9:00AM - 5:00PM",
            "sunday": "9:00AM - 5:00PM",
            "thursday": "9:00AM - 5:00PM",
            "tuesday": "9:00AM - 5:00PM",
            "wednesday": "9:00AM - 5:00PM"
          }
        }
      ],
      "parkCode": "abli",
      "pressEmail": "",
      "relevanceScore": 1,
      "states": "KY",
      "superintendentName": "",
      "topics": [
        {
          "id": "D10852A3-443C-4743-A5FA-6DD6D2A054B3",
          "name": "Birthplace"
        }
      ],
      "url": "https://www.nps.gov/abli/index.htm",
      "weatherInfo": "There are four distinct seasons in Central Kentucky. However, temperature and weather conditions can vary widely within those seasons. Spring and Fall are ge..."
    }
  ],
  "start": 0,
  "total": 475
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].parkCode` | A short, unique alphanumeric identifier assigned to the NPS site, such as 'abli'. |
| `results[].fullName` | The complete formal title of the park or national historical site. |
| `results[].latitude` | The North-South coordinate of the park centroid in decimal degrees. |
| `results[].longitude` | The East-West coordinate of the park centroid in decimal degrees. |
| `results[].operatingHours[].standardHours` | An object detailing the daily opening and closing hours for a specific park unit. |
| `results[].entranceFees[].cost` | The admission fee amount formatted as a decimal string in US dollars. |
| `results[].activities[].name` | The name of a recreational activity available within the park, such as 'Astronomy'. |
| `results[].addresses[].postalCode` | The US ZIP code associated with the physical or mailing address of the site. |
| `results[].contacts.phoneNumbers[].phoneNumber` | The contact telephone number for the park's primary administrative office. |

### Notes

- Pagination is configured using the `limit` parameter (ranging from 1 to 50, default 10) and the zero-based `start` record offset.
- Multiple values for `parkCode` and `stateCode` must be submitted as comma-separated lists, such as 'CA,UT' or 'yose,grca'.
- Use the returned `parkCode` values to query companion endpoints like [national-park-service/visitor-centers](visitor-centers.md) and [national-park-service/campgrounds](campgrounds.md).
- Data comes from National Park Service and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/national-park-service/search.json`](../../../catalog/models/national-park-service/search.json) · Store page: https://www.sandbase.ai/model/national-park-service/search
