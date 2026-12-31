# Events Location Search API: pricing, parameters and code examples

`firecrawl-events/search` · data API · Events · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/events.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=firecrawl-events%2Fsearch#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Find upcoming events in a place: concerts, sports, theatre, comedy, festivals, nightlife and family events, with title, date, start time, venue, city, category, price or free, the ticket seller and its link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=firecrawl-events%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=firecrawl-events%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "firecrawl-events/search", "query": "concerts in Austin this weekend"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('firecrawl-events/search', {'query': 'concerts in Austin this weekend'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("firecrawl-events/search", {
  "query": "concerts in Austin this weekend"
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
	result, err := c.Run(ctx, "firecrawl-events/search", sandbase.Params{
		"query": "concerts in Austin this weekend",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/firecrawl-events/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | What and where, such as concerts in Austin this weekend, comedy in London or festivals in Chicago in July. Up to 300 characters.  |
| `country` | string |  | Two-letter country code, such as us or gb, for events across that whole country. Not with location.  |
| `location` | string |  | City the search comes from, such as Austin, Texas, United States. A place named in query wins. Not with country.  |

## Details

The Events Search API returns upcoming public events such as concerts, sports, festivals, and comedy shows for a specified topic, time, and place. It takes a text query describing the activity and location, with optional location or country overrides. Results include event titles, venues, dates, start times, ticket links, and tokens for retrieving full details.

### Use cases

- Populate a weekend activity guide for a city with local concerts and comedy shows.
- Display upcoming events happening near a user based on their current city.
- Track festival listings and dates across an entire country using two-letter country codes.
- Retrieve event tokens to query for deeper venue ratings, descriptions, and ticket seller options.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/firecrawl-events/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "concerts in Austin this weekend"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | What and where, such as concerts in Austin this weekend, comedy in London or festivals in Chicago in July. Up to 300 characters. |
| `location` | string | No | City the search comes from, such as Austin, Texas, United States. A place named in query wins. Not with country. |
| `country` | string | No | Two-letter country code, such as us or gb, for events across that whole country. Not with location. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "events": [
    {
      "address": "Austin, TX",
      "category": "Live DJ set",
      "date": "Sat, Jan 2",
      "event_token": "EuIHCqIHQUREYldlWVNnbjN4TXRwRzZyajdmc2NjY0RrMW0wOEZBRnV0WGRpRVpVUEVwODNCRXVkeDFVR0ptRVBkNTJWX0xnb3dfT2llaVRvdng2U1pOVjkxZ3V6cDJuaThkREwtUUM0aUJ2X096aEpnRy1wN...",
      "link": "https://www.bandsintown.com/e/109178406?came_from=289&utm_medium=web&utm_campaign=event",
      "position": 1,
      "seller": "bandsintown.com",
      "start_time": "Jan 2, 11:45 PM",
      "title": "Vandelux",
      "venue": "Mayfair Austin"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `events[]` | Array of event objects matching the search criteria, listed in order of relevance. |
| `events[].title` | Name of the event or performing artist. |
| `events[].date` | Formatted calendar date of the event, such as 'Sat, Jan 2'. |
| `events[].start_time` | Date and start time formatted as text, such as 'Jan 2, 11:45 PM'. |
| `events[].venue` | Name of the location or venue hosting the event. |
| `events[].address` | City and state or locality where the event takes place. |
| `events[].category` | Classification of the event, such as 'Live DJ set' or 'Soul and funk show'. |
| `events[].link` | Direct URL to the ticketing page or event listing. |
| `events[].seller` | Domain name of the ticket provider or listing website. |
| `events[].event_token` | Opaque identifier used to fetch full event descriptions and venue details. |

### Notes

- Queries should combine activity, location, and timeframe (for example, 'concerts in Austin this weekend'); overly narrow searches may return an empty list.
- The 'location' and 'country' parameters are mutually exclusive and cannot be passed in the same request.
- Each search call returns a single page of results without pagination controls.
- Data comes from Events and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/firecrawl-events/search.json`](../../../catalog/models/firecrawl-events/search.json) · Store page: https://www.sandbase.ai/model/firecrawl-events/search
