# AllEvents Global City Events List City Events API: pricing, parameters and code examples

`allevents-in/list-city-events` · data API · AllEvents Global City Events · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/allevents-global-city-events.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=allevents-in%2Flist-city-events#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering upcoming concerts, conferences, workshops, festivals, and local events in any city listed on AllEvents.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=allevents-in%2Flist-city-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=allevents-in%2Flist-city-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "allevents-in/list-city-events", "city": "london"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('allevents-in/list-city-events', {'city': 'london'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("allevents-in/list-city-events", {
  "city": "london"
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
	result, err := c.Run(ctx, "allevents-in/list-city-events", sandbase.Params{
		"city": "london",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/allevents-in/list-city-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `city` | string | yes | City slug on allevents.in (e.g. 'london', 'new-york', 'bangalore', 'berlin').  |
| `limit` | number |  | Maximum number of events to return (default 30, max 100).  |
| `query` | string |  | Optional case-insensitive substring filter applied to event name, venue, or organizer.  |
| `category` | string |  | Optional category slug (e.g. 'music', 'business', 'food-drinks', 'workshops', 'sports', 'comedy').  |

## Details

This API lists upcoming events in a specified city from AllEvents. It requires a city slug and accepts optional parameters to filter by category slug, search keywords, and a result limit.

### Use cases

- Displaying upcoming local concerts, festivals, and gatherings on a city guide website.
- Monitoring business conferences and professional workshops scheduled in target cities.
- Searching for events at specific venues or organized by specific hosts using keyword matching.
- Populating travel planning itineraries with city-specific entertainment options.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/allevents-in/list-city-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"city": "london"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional category slug (e.g. 'music', 'business', 'food-drinks', 'workshops', 'sports', 'comedy'). |
| `city` | string | Yes | City slug on allevents.in (e.g. 'london', 'new-york', 'bangalore', 'berlin'). |
| `limit` | number | No | Maximum number of events to return (default 30, max 100). |
| `query` | string | No | Optional case-insensitive substring filter applied to event name, venue, or organizer. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "city": "london",
  "item_count": 30,
  "items": [
    {
      "country": "GB",
      "currency": "GBP",
      "end_date": "2027-01-01",
      "image": "https://cdn-ip.allevents.in/s/rs:fill:500:250/g:sm/sh:100/aHR0cHM6Ly9jZG4tYXouYWxsZXZlbnRzLmluL2V2ZW50czEvYmFubmVycy9iMjAwNDUxZjM5ZmE0MGVmMDJmZDJkMThlMzJmMjY...",
      "locality": "London",
      "name": "New Year Eve Fireworks",
      "organizer": "London Nightlife Retail",
      "price": "54.88",
      "start_date": "2026-12-31",
      "url": "https://allevents.in/london/new-year-eve-fireworks/100002003912507253",
      "venue_name": "lastminute.com London Eye"
    }
  ],
  "source_url": "https://allevents.in/london",
  "total": 71
}
```

### Response fields

| Field | Meaning |
|---|---|
| `city` | The city slug provided in the request query. |
| `item_count` | The number of event items returned in the current response. |
| `total` | The total number of available events matching the search criteria. |
| `items[].name` | The title or name of the event. |
| `items[].start_date` | The start date of the event formatted as YYYY-MM-DD. |
| `items[].end_date` | The end date of the event formatted as YYYY-MM-DD. |
| `items[].venue_name` | The name or street location of the venue hosting the event. |
| `items[].price` | The ticket price as a string, or null if free or unlisted. |
| `items[].currency` | The three-letter currency code for the ticket price, or null if not applicable. |
| `items[].url` | The full web URL to the event's listing page on AllEvents. |

### Notes

- The `city` parameter requires a valid city slug (such as `london` or `new-york`), matching URL paths on allevents.in.
- The `limit` parameter defaults to 30 events and accepts a maximum value of 100.
- The `query` parameter performs a case-insensitive substring search across the event name, venue, and organizer fields.
- To retrieve full details for a specific listing found in the results, use the [allevents-in/get-event](get-event.md) endpoint.
- Data comes from AllEvents Global City Events and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/allevents-in/list-city-events.json`](../../../catalog/models/allevents-in/list-city-events.json) · Store page: https://www.sandbase.ai/model/allevents-in/list-city-events
