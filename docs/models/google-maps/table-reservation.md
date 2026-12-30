# Google Maps Table Reservations API: pricing, parameters and code examples

`google-maps/table-reservation` · data API · Google Maps · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/google-maps.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=google-maps%2Ftable-reservation#inspect)

**Price:** $0.01 per call · **Modes:** sync

Retrieve dining reservation time slots, party size options, and booking links for venues on Google Maps using a reservation token.

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=google-maps%2Ftable-reservation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=google-maps%2Ftable-reservation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "google-maps/table-reservation", "reservation_token": "tiKXhaRLr-0"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('google-maps/table-reservation', {'reservation_token': 'tiKXhaRLr-0'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("google-maps/table-reservation", {
  "reservation_token": "tiKXhaRLr-0"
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
	result, err := c.Run(ctx, "google-maps/table-reservation", sandbase.Params{
		"reservation_token": "tiKXhaRLr-0",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/google-maps/table-reservation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `hl` | string |  | Parameter defines the language to use for the Google Maps Table Reservation search. It's a two or three-letter language code. (e.g., en for English, es for Spanish, or fr for French), optionally followed by a…  |
| `date` | string |  | Parameter defines the date of the reservation in the place's time zone. The format is **YYYY-MM-DD**. e.g. 2027-01-02. It can't be more than 1 year from now. Defaults to the date suggested by Google Maps. The date used…  |
| `time` | string |  | Parameter defines the time of the reservation in the place's time zone. The format is **HH:MM** (24-hour). e.g. 19:30. Time slots around this time are returned. Defaults to the time suggested by Google Maps. The time…  |
| `party_size` | string |  | Parameter defines the number of guests. Defaults to 2, or to the smallest party size of the place when it doesn't take parties of 2. Supported party sizes depend on the place and are returned in party_sizes.  |
| `reservation_token` | string | yes | Parameter defines the reservation token of the place. It's returned as reservation_token, along with a ready-to-use serpapi_google_maps_table_reservation_link, for places with a "Reserve a table" button in the [local…  |

## Details

This endpoint returns real-time dining availability, reservation options, and provider details for locations on Google Maps. It accepts a unique reservation token alongside optional date, time, party size, and language parameters. Responses detail specific seating zones, time slots, and place metadata.

### Use cases

- Check open dining slots across multiple restaurants for specific dinner times.
- Display available party sizes and table booking providers on local business directories.
- Integrate real-time restaurant availability into travel and itinerary planning tools.
- Monitor table reservation openings for popular dining venues on specific dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/google-maps/table-reservation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"reservation_token": "tiKXhaRLr-0"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `reservation_token` | string | Yes | Parameter defines the reservation token of the place. It's returned as reservation_token, along with a ready-to-use serpapi_google_maps_table_reservation_link, for places with a "Reserve a table" button in the [local results](https://serpapi.com/maps-local-results) and [place results](https://serpapi.com/maps-place-results) of [Google Maps API](https://serpapi.com/google-maps-api), the [local results](https://serpapi.com/local-results) of [Google Local API](https://serpapi.com/google-local-api), and the [local results](https://serpapi.com/local-pack) and [knowledge graph](https://serpapi.com/knowledge-graph) of [Google Search API](https://serpapi.com/search-api). It can also be found in the Google Maps "Reserve a table" URL. For example, the reservation token for the URL https://www.google.com/maps/reserve/v/dine/c/P4ZcZa8maDw is P4ZcZa8maDw. |
| `hl` | string | No | Parameter defines the language to use for the Google Maps Table Reservation search. It's a two or three-letter language code. (e.g., en for English, es for Spanish, or fr for French), optionally followed by a two-letter or three-digit region code (e.g., en-gb for British English, or es-419 for Latin American Spanish). Defaults to en. Head to the [Google languages page](https://serpapi.com/google-languages) for a full list of supported Google languages. |
| `party_size` | string | No | Parameter defines the number of guests. Defaults to 2, or to the smallest party size of the place when it doesn't take parties of 2. Supported party sizes depend on the place and are returned in party_sizes. |
| `date` | string | No | Parameter defines the date of the reservation in the place's time zone. The format is **YYYY-MM-DD**. e.g. 2027-01-02. It can't be more than 1 year from now. Defaults to the date suggested by Google Maps. The date used is returned in search_information. |
| `time` | string | No | Parameter defines the time of the reservation in the place's time zone. The format is **HH:MM** (24-hour). e.g. 19:30. Time slots around this time are returned. Defaults to the time suggested by Google Maps. The time used is returned in search_information. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "booking_providers": [
    {
      "source": "OpenTable",
      "source_icon": "https://lh3.googleusercontent.com/sbdef/AD3YGY1jqlyfvVUmf7a_J2azW9hA4hFk9Qu-93_hYXjL5xIU9lNGKnEdQqdk7KBadXhy_M9HTo3SEjogdi8FBHz1kdvDg6Sr"
    }
  ],
  "party_sizes": [
    1
  ],
  "place_info": {
    "address": "54 Prince St, New York, NY 10012, USA",
    "data_cid": "1658283866188046846",
    "data_id": "0x89c259a16099ee7d:0x17036863ece661fe",
    "gps_coordinates": {
      "latitude": 40.723459999999996,
      "longitude": -73.9963118
    },
    "images": [
      "https://lh3.googleusercontent.com/grass-cs/AL4_8WgnJ8X6QLaGxlzeTC4wYEyXiemrnZTNAATseCtbj6z0zhkuByQVMOh82MPNpx1xJjXVztPh-y6DXpX6nqDvxHjbezudgyOs8G9DW6ofs95Wsy..."
    ],
    "kgmid": "/g/11kz93xntz",
    "operating_hours": {
      "friday": "11:30 AM–10:30 PM",
      "monday": "11:30 AM–10:00 PM",
      "saturday": "10:00 AM–10:30 PM",
      "sunday": "10:00 AM–9:30 PM",
      "thursday": "11:30 AM–12:00 AM",
      "tuesday": "11:30 AM–10:00 PM",
      "wednesday": "11:30 AM–10:00 PM"
    },
    "phone": "(212) 380-8202",
    "place_id": "ChIJfe6ZYKFZwokR_mHm7GNoAxc",
    "rating": 4.8,
    "reviews": 8823,
    "serpapi_google_maps_link": "https://serpapi.com/search.json?engine=google_maps&hl=en&place_id=ChIJfe6ZYKFZwokR_mHm7GNoAxc",
    "serpapi_link": "https://serpapi.com/search.json?engine=google&hl=en&kgmid=%2Fg%2F11kz93xntz&q=La+Pecora+Bianca+SoHo",
    "timezone": "America/New_York",
    "title": "La Pecora Bianca SoHo",
    "type": "Italian Restaurant",
    "website": "https://www.lapecorabianca.com/"
  },
  "reservation_options": [
    {
      "time_slots": [
        {
          "available": true,
          "booking_options": [
            {
              "booking_provider_index": 0,
              "duration": 5400
            }
          ],
          "time_iso8601": "2026-12-28T18:00:00-05:00"
        }
      ],
      "title": "Restaurant"
    }
  ],
  "search_information": {
    "date": "2026-12-28",
    "party_size": 2,
    "time": "19:00"
  },
  "search_metadata": {
    "created_at": "2026-12-28 03:50:32 UTC",
    "google_maps_table_reservation_url": "https://www.google.com/maps/reserve/v/dine/c/tiKXhaRLr-0?hl=en",
    "id": "6b31dc8828b11162ed08ae45",
    "json_endpoint": "https://serpapi.com/searches/U5i1Bw66KAlOw9seopEVUT-pWKcgLkA75nCGWlP7NKo/6b31dc8828b11162ed08ae45.json",
    "markdown_endpoint": "https://serpapi.com/searches/U5i1Bw66KAlOw9seopEVUT-pWKcgLkA75nCGWlP7NKo/6b31dc8828b11162ed08ae45.md",
    "prettify_html_file": "https://serpapi.com/searches/U5i1Bw66KAlOw9seopEVUT-pWKcgLkA75nCGWlP7NKo/6b31dc8828b11162ed08ae45.prettify",
    "processed_at": "2026-12-28 03:50:32 UTC",
    "raw_html_file": "https://serpapi.com/searches/U5i1Bw66KAlOw9seopEVUT-pWKcgLkA75nCGWlP7NKo/6b31dc8828b11162ed08ae45.html",
    "status": "Success",
    "total_time_taken": 0.45
  },
  "search_parameters": {
    "engine": "google_maps_table_reservation",
    "hl": "en",
    "reservation_token": "tiKXhaRLr-0"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `booking_providers[].source` | The name of the third-party reservation service handling bookings for the venue. |
| `party_sizes[]` | Supported guest counts accepted by the venue for reservations. |
| `place_info.title` | The official name of the dining establishment. |
| `place_info.operating_hours` | The daily business hours for each day of the week. |
| `reservation_options[].title` | The designated seating area or category for the reservation, such as indoor or outdoor. |
| `reservation_options[].time_slots[].time_iso8601` | The reservation slot time expressed in ISO 8601 format including timezone offset. |
| `reservation_options[].time_slots[].available` | Indicates whether the specific reservation slot can be booked. |
| `reservation_options[].time_slots[].booking_options[].duration` | The reserved seating duration for the slot measured in seconds. |
| `search_information.date` | The calendar date applied to the reservation search query. |

### Notes

- The reservation date must follow the YYYY-MM-DD format and cannot be set more than 1 year in advance.
- The time parameter requires 24-hour HH:MM format and evaluates slots relative to the venue's local timezone.
- Party sizes default to 2 or the venue's minimum accepted party size if not specified.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/google-maps/table-reservation.json`](../../../catalog/models/google-maps/table-reservation.json) · Store page: https://www.sandbase.ai/model/google-maps/table-reservation
