# AllEvents Global City Events Venue & Ticket Details API: pricing, parameters and code examples

`allevents-in/get-event` · data API · AllEvents Global City Events · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/allevents-global-city-events.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=allevents-in%2Fget-event#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Fetching complete metadata, venue location, description, and ticket details for an AllEvents event URL returned by list_city_events.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=allevents-in%2Fget-event#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=allevents-in%2Fget-event#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "allevents-in/get-event", "url": "https://allevents.in/london/jesus-christ-superstar/300042736470"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('allevents-in/get-event', {'url': 'https://allevents.in/london/jesus-christ-superstar/300042736470'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("allevents-in/get-event", {
  "url": "https://allevents.in/london/jesus-christ-superstar/300042736470"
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
	result, err := c.Run(ctx, "allevents-in/get-event", sandbase.Params{
		"url": "https://allevents.in/london/jesus-christ-superstar/300042736470",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/allevents-in/get-event` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | An AllEvents event URL on allevents.in (e.g. 'https://allevents.in/london/jesus-christ-superstar/300042736470').  |

## Details

This API retrieves full structured metadata for a single event hosted on allevents.in. It requires a valid AllEvents event URL as its input parameter. The response provides event timing, full descriptions, location coordinates, venue addresses, and ticketing information.

### Use cases

- Populate detailed event pages with venue addresses and geographic coordinates from previously discovered event URLs.
- Verify event scheduling changes, status, and start or end timestamps for calendar synchronization.
- Extract banner image links and descriptions for local event recommendation guides.
- Retrieve ticketing URLs and pricing data when following up on events discovered via city search feeds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/allevents-in/get-event" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://allevents.in/london/jesus-christ-superstar/300042736470"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | An AllEvents event URL on allevents.in (e.g. 'https://allevents.in/london/jesus-christ-superstar/300042736470'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attendance_mode": "https://schema.org/OfflineEventAttendanceMode",
  "country": "GB",
  "currency": null,
  "description": "The award-winning production of Jesus Christ Superstar features Sam Ryder and the iconic score, including Gethsemane and Superstar.",
  "end_date": "2027-01-09T14:30:00+00:00",
  "event_status": "https://schema.org/EventScheduled",
  "image": "https://cdn-az.allevents.in/events8/banners/6904f5b19d37cb1cfe18e3e9e46d467181430246a8a6c5410ca7f37a8693ebd6-rimg-w1024-h768-dc181818-gmir.jpg?v=1789406643",
  "latitude": 51.51291,
  "locality": "London",
  "longitude": -0.120349,
  "name": "Jesus Christ Superstar",
  "organizer": null,
  "price": null,
  "region": "EN",
  "source_url": "https://allevents.in/london/jesus-christ-superstar/300042736470",
  "start_date": "2026-10-17T19:00:00+00:00",
  "street_address": "Catherine Street",
  "ticket_url": null,
  "venue_name": "Theatre Royal Drury Lane"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The title or name of the event. |
| `description` | The full text description outlining the event's details. |
| `start_date` | The event starting timestamp in ISO 8601 format with UTC offset. |
| `end_date` | The event ending timestamp in ISO 8601 format with UTC offset. |
| `attendance_mode` | Schema.org URL indicating whether the event is online, offline, or mixed. |
| `event_status` | Schema.org URL representing the operational status, such as EventScheduled. |
| `venue_name` | The name of the physical building or venue hosting the event. |
| `street_address` | The physical street address of the event venue. |
| `latitude` | The geographic latitude coordinate of the venue as a float. |
| `longitude` | The geographic longitude coordinate of the venue as a float. |

### Notes

- The input `url` must be a fully qualified allevents.in event page link, such as those returned by [allevents-in/list-city-events](list-city-events.md).
- Fields like `price`, `currency`, `organizer`, and `ticket_url` will return `null` if the listing does not have ticketing or host data attached.
- Timestamps in `start_date` and `end_date` are returned as ISO 8601 formatted strings with time zone offsets.
- Data comes from AllEvents Global City Events and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/allevents-in/get-event.json`](../../../catalog/models/allevents-in/get-event.json) · Store page: https://www.sandbase.ai/model/allevents-in/get-event
