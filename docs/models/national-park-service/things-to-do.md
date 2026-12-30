# National Park Service Things to Do API: pricing, parameters and code examples

`national-park-service/things-to-do` · data API · National Park Service · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-park-service.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=national-park-service%2Fthings-to-do#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

NPS things to do in a park or state, including hikes and trails: description, duration, season, time of day, fees, reservation and pet rules, accessibility and location.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Fthings-to-do#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Fthings-to-do#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "national-park-service/things-to-do"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('national-park-service/things-to-do', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("national-park-service/things-to-do", {});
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
	result, err := c.Run(ctx, "national-park-service/things-to-do", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/national-park-service/things-to-do` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Free-text search term, e.g. waterfall.  |
| `limit` | number |  | Results per page, 1 to 50. Default 10.  |
| `start` | number |  | Zero-based offset of the first result, for paging.  |
| `parkCode` | string |  | Comma-separated NPS park codes, e.g. yose or yose,grca. Find a code with parks/search.  |
| `stateCode` | string |  | Comma-separated two-letter US state codes, e.g. CA or UT,AZ.  |

## Details

This API returns recreational activities across U.S. National Park Service sites, including hikes, tours, and educational programs. Clients can query activities by specific park codes, state codes, or free-text keywords with pagination controls.

### Use cases

- Search for hiking trails and walking paths within a designated national park.
- Filter park activities by pet restrictions and fee requirements.
- Retrieve accessibility details and estimated durations for self-guided tours.
- Display seasonal activity recommendations alongside geographical coordinates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/national-park-service/things-to-do" \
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
      "accessibilityInformation": "<p>The quarter-mile walking trail on the park grounds is fully accessible for people using wheelchairs, walkers, and other assisted mobility devices. However...",
      "activities": [
        {
          "id": "A0631906-9672-4583-91DE-113B93DB6B6E",
          "name": "Self-Guided Tours - Walking"
        }
      ],
      "activityDescription": "",
      "age": "",
      "ageDescription": "",
      "amenities": [],
      "arePetsPermitted": "true",
      "arePetsPermittedWithRestrictions": "false",
      "credit": "",
      "doFeesApply": "false",
      "duration": "10-30 Minutes",
      "durationDescription": "Individual visitors spend varying amounts of time exploring the park grounds on their own. Total walking amount to see all five trees is roughly one half mile. ",
      "feeDescription": "",
      "geometryPoiId": "",
      "id": "8DE6213A-125F-447B-876F-DC9935B62977",
      "images": [
        {
          "altText": "A collection of trees in the fall with a mix of red colors surround a green two-story frame house.",
          "caption": "The White Haven estate in the fall",
          "credit": "NPS",
          "crops": [
            {
              "aspectRatio": "1.78",
              "url": "https://www.nps.gov/common/uploads/cropped_image/primary/E56D30EE-E806-A353-497F04D02A85079A.jpg"
            }
          ],
          "description": "",
          "title": "White Haven Fall 2015",
          "url": "https://www.nps.gov/common/uploads/cropped_image/E56D30EE-E806-A353-497F04D02A85079A.jpg"
        }
      ],
      "isReservationRequired": "false",
      "latitude": "",
      "location": "Park Grounds",
      "locationDescription": "",
      "longDescription": "<h4>Living Witnesses to History</h4> <p>Nature was important element for all who lived at White Haven in the 19th century. Whether it was the enslaved labore...",
      "longitude": "",
      "petsDescription": "All pets must be on a leash. ",
      "relatedOrganizations": [],
      "relatedParks": [
        {
          "designation": "National Historic Site",
          "fullName": "Ulysses S Grant National Historic Site",
          "name": "Ulysses S Grant",
          "parkCode": "ulsg",
          "states": "MO",
          "url": "https://www.nps.gov/ulsg/index.htm"
        }
      ],
      "relevanceScore": 1,
      "reservationDescription": "",
      "season": [
        "Winter"
      ],
      "seasonDescription": "Check local weather conditions before taking this self-guided tour. ",
      "shortDescription": "Numerous trees of historic and natural significance are on the park grounds today. Explore five of these trees by taking a self-guided tour of the park grounds.",
      "tags": [
        "Ulysses S Grant National Historic Site"
      ],
      "timeOfDay": [
        "Day"
      ],
      "timeOfDayDescription": "",
      "title": "Historic Tree Tour",
      "topics": [
        {
          "id": "1F833C99-A75D-4F9E-9256-B96523485466",
          "name": "Farming and Agriculture"
        }
      ],
      "url": "https://www.nps.gov/thingstodo/historic-tree-tour.htm"
    }
  ],
  "start": 0,
  "total": 3577
}
```

### Response fields

| Field | Meaning |
|---|---|
| `limit` | The maximum number of activity records returned in the current page. |
| `results[].id` | A unique alphanumeric identifier for the activity. |
| `results[].title` | The official name or headline of the activity. |
| `results[].shortDescription` | A brief summary of what the activity entails. |
| `results[].accessibilityInformation` | HTML-formatted details regarding physical accessibility, terrain conditions, and mobility device accommodation. |
| `results[].arePetsPermitted` | A string boolean ('true' or 'false') indicating whether pets are allowed. |
| `results[].doFeesApply` | A string boolean ('true' or 'false') indicating if access requires an entrance or activity fee. |
| `results[].latitude` | The geographic latitude coordinate for the activity location, or an empty string if unspecified. |
| `results[].longitude` | The geographic longitude coordinate for the activity location, or an empty string if unspecified. |
| `results[].relatedParks[].parkCode` | The four-letter National Park Service park code associated with the activity. |

### Notes

- Pagination is controlled using the `start` zero-based offset and `limit` (accepts 1 to 50, defaulting to 10).
- Boolean flags like `arePetsPermitted`, `doFeesApply`, and `isReservationRequired` are returned as strings rather than native JSON booleans.
- To find alphanumeric four-letter park codes for the `parkCode` parameter, use the [national-park-service/search](search.md) endpoint.
- Data comes from National Park Service and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/national-park-service/things-to-do.json`](../../../catalog/models/national-park-service/things-to-do.json) · Store page: https://www.sandbase.ai/model/national-park-service/things-to-do
