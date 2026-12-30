# National Park Service Events API: pricing, parameters and code examples

`national-park-service/events` · data API · National Park Service · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-park-service.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=national-park-service%2Fevents#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Scheduled NPS events in a park or state over a date range: ranger programs, tours, talks and festivals, with dates, times, fees, registration and location.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Fevents#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Fevents#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "national-park-service/events", "parkCode": "yose", "pageSize": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('national-park-service/events', {'parkCode': 'yose', 'pageSize': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("national-park-service/events", {
  "parkCode": "yose",
  "pageSize": 10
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
	result, err := c.Run(ctx, "national-park-service/events", sandbase.Params{
		"parkCode": "yose",
		"pageSize": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/national-park-service/events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Free-text search term, e.g. waterfall.  |
| `dateEnd` | string |  | Last date, YYYY-MM-DD.  |
| `pageSize` | number |  | Events per page, 1 to 50. Default 10.  |
| `parkCode` | string |  | Comma-separated NPS park codes, e.g. yose or yose,grca. Find a code with parks/search.  |
| `dateStart` | string |  | First date, YYYY-MM-DD.  |
| `stateCode` | string |  | Comma-separated two-letter US state codes, e.g. CA or UT,AZ.  |
| `pageNumber` | number |  | Page number, from 1.  |

## Details

This API returns scheduled National Park Service events, such as ranger tours, workshops, walks, and educational programs. Queries can be filtered by park codes, two-letter state codes, date ranges, or free-text keywords. Each record includes session dates and times, recurring schedule rules, meeting locations, and registration details.

### Use cases

- Displaying daily ranger-led walks and talks within a national park visitor guide.
- Filtering upcoming weekend public programs and photography classes across a specific state.
- Checking whether a scheduled tour requires advance reservations and locating the signup link.
- Plotting event meeting locations on an interactive park map using latitude and longitude coordinates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/national-park-service/events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"parkCode": "yose", "pageSize": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `parkCode` | string | No | Comma-separated NPS park codes, e.g. yose or yose,grca. Find a code with parks/search. |
| `stateCode` | string | No | Comma-separated two-letter US state codes, e.g. CA or UT,AZ. |
| `q` | string | No | Free-text search term, e.g. waterfall. |
| `dateStart` | string | No | First date, YYYY-MM-DD. |
| `dateEnd` | string | No | Last date, YYYY-MM-DD. |
| `pageSize` | number | No | Events per page, 1 to 50. Default 10. |
| `pageNumber` | number | No | Page number, from 1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "page_number": 1,
  "page_size": 10,
  "results": [
    {
      "cancelleddatelist": [],
      "category": "Regular Event",
      "categoryid": "1",
      "contactemailaddress": "",
      "contactname": "",
      "contacttelephonenumber": "",
      "date": "2026-12-28",
      "dateend": "2027-12-31",
      "dates": [
        "2026-12-28"
      ],
      "datestart": "2024-09-25",
      "datetimecreated": "2024-09-15T15:45:30.59",
      "datetimeupdated": "2026-11-23T16:02:19.91",
      "description": "<p>Learn about the history behind Yosemite’s famous luxury hotel on this complimentary one-hour tour.<br />Meet on the hotel’s back lawn.</p>\n<p><em>Program ...",
      "eventid": "103567",
      "feeinfo": "This is a free tour.",
      "id": "A830D842-CD55-93A2-C8F37737529AECFA",
      "imageidlist": "42889",
      "images": [
        {
          "altText": "Logo for Yosemite Hospitality",
          "caption": "This program is hosted by Yosemite Hospitality.",
          "credit": "YH",
          "id": "",
          "imageid": "42889",
          "ordinal": "1",
          "path": "/common/uploads/event_calendar/E77080EC-F9CC-DD17-9E5CE3872EF52CAB.jpg",
          "title": "",
          "url": "/common/uploads/event_calendar/E77080EC-F9CC-DD17-9E5CE3872EF52CAB.jpg"
        }
      ],
      "infourl": "",
      "isallday": "false",
      "isfree": "true",
      "isrecurring": "true",
      "isregresrequired": "false",
      "latitude": "37.746295",
      "location": "Meet at The Ahwahnee hotel, on the back lawn. (Limited parking at The Ahwahnee—use shuttle stop 3 or walk 15 minutes from Yosemite Village Parking.)",
      "longitude": "-119.574352",
      "organizationname": "",
      "parkfullname": "Yosemite National Park",
      "portalname": "",
      "recurrencedateend": "2027-12-31",
      "recurrencedatestart": "2024-09-25",
      "recurrencerule": "DTSTART=20240925T070000Z;UNTIL=20271231T080000Z;FREQ=DAILY;WKST=SU;COUNT=0;INTERVAL=1",
      "regresinfo": "Drop-in only.",
      "regresurl": "",
      "risdpoiid": "2f2a813c-194c-4551-84de-34f00adef592",
      "sitecode": "yose",
      "sitetype": "park",
      "subjectname": "",
      "tags": [],
      "timeinfo": ""
    }
  ],
  "total": 14
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of events matching the request parameters across all pages. |
| `results[].title` | Public name or headline of the event or program. |
| `results[].parkfullname` | Full official name of the park hosting the event. |
| `results[].location` | Written directions or meeting point description within the park. |
| `results[].latitude` | Latitude coordinate of the event meeting site as a decimal string. |
| `results[].feeinfo` | Details on admission costs, ticket pricing, or whether the program is free. |
| `results[].isregresrequired` | String boolean ("true" or "false") stating whether advance registration or a reservation is required. |
| `results[].regresurl` | Web address for reserving tickets or registering for the program. |
| `results[].recurrencerule` | Standard iCalendar recurrence rule string defining repeat intervals and frequencies. |
| `results[].times[].timestart` | Scheduled start time for the event session in 12-hour format with AM or PM. |

### Notes

- Park codes such as "yose" can be resolved using [national-park-service/search](search.md).
- Date range filters dateStart and dateEnd must follow the YYYY-MM-DD format.
- Boolean response fields, including isfree, isrecurring, and isregresrequired, are formatted as strings ("true" or "false") rather than native JSON booleans.
- Pagination is configured using pageNumber (starting at 1) and pageSize (from 1 to 50, defaulting to 10).
- Data comes from National Park Service and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/national-park-service/events.json`](../../../catalog/models/national-park-service/events.json) · Store page: https://www.sandbase.ai/model/national-park-service/events
