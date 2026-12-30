# Luma Discover Events API: pricing, parameters and code examples

`luma/discover-events` · data API · Luma · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/luma.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=luma%2Fdiscover-events#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find upcoming tech, AI, crypto, or local city events listed on Luma Discover.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=luma%2Fdiscover-events#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=luma%2Fdiscover-events#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "luma/discover-events"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('luma/discover-events', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("luma/discover-events", {});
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
	result, err := c.Run(ctx, "luma/discover-events", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/luma/discover-events` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `continuation` | string |  | Continuation.  |
| `place_api_id` | string |  | Optional Luma discover place API ID (e.g. discplace-Izx1rQVSh8njYpP for NYC).  |
| `category_slug` | string |  | Optional Luma discover category slug (e.g. ai, tech, crypto, climate).  |

## Details

This API retrieves public upcoming events listed on Luma Discover. It supports filtering by event category slug or city place identifier, along with cursor-based pagination. Requests can be submitted with an empty body to fetch general upcoming events.

### Use cases

- Find upcoming tech, AI, and crypto meetups filtered by category.
- Track public Luma events scheduled within a specific city or region.
- Aggregate local networking sessions and workshops for an event discovery calendar.
- Monitor registration counts and host details for competitive event research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/luma/discover-events" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_slug` | string | No | Optional Luma discover category slug (e.g. ai, tech, crypto, climate). |
| `continuation` | string | No | Continuation. |
| `limit` | number | No | Limit. |
| `place_api_id` | string | No | Optional Luma discover place API ID (e.g. discplace-Izx1rQVSh8njYpP for NYC). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_slug": null,
  "count": 9,
  "has_more": true,
  "items": [
    {
      "api_id": "evt-nJnV70jyGcFsQQT",
      "calendar_name": "Personal",
      "calendar_slug": null,
      "cover_url": "https://images.lumacdn.com/uploads/xe/49f09c3d-2fd8-4588-8149-be967598c4bc.png",
      "end_at": "2026-12-29T00:00:00.000Z",
      "guest_count": 39,
      "hosts": [
        {
          "api_id": "usr-YhzP9qNKGUJaaHT",
          "avatar_url": "https://images.lumacdn.com/avatars/tz/ff8e440e-8491-44b2-ace1-66ca7672f0ed.jpg",
          "is_verified": false,
          "name": "Chris Ewing"
        }
      ],
      "is_free": true,
      "location": {
        "address": "BJ's Restaurant & Brewhouse",
        "city": "Columbia",
        "country": "United States",
        "country_code": "US",
        "full_address": "BJ's Restaurant & Brewhouse, 6181 Columbia Crossing Cir, Columbia, MD 21045, USA",
        "latitude": 39.195334599999995,
        "location_type": "offline",
        "longitude": -76.8142824,
        "region": "Maryland"
      },
      "name": "Founders & Friends — A Year-End Happy Hour",
      "require_approval": false,
      "slug": "r0a6nm63",
      "start_at": "2026-12-28T21:00:00.000Z",
      "ticket_count": 39,
      "timezone": "America/New_York",
      "url": "https://luma.com/r0a6nm63",
      "visibility": "public"
    }
  ],
  "limit": 10,
  "place_api_id": null,
  "source_url": "https://api2.luma.com/discover/get-paginated-events?pagination_limit=10"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].api_id` | Unique Luma identifier for the event, prefixed with evt-. |
| `items[].name` | Title of the event. |
| `items[].start_at` | Event start time formatted as an ISO 8601 UTC timestamp. |
| `items[].end_at` | Event end time formatted as an ISO 8601 UTC timestamp. |
| `items[].timezone` | IANA timezone identifier for the event location, such as America/New_York. |
| `items[].is_free` | Boolean indicating whether the event is free to attend. |
| `items[].guest_count` | Total number of registered attendees. |
| `items[].location.full_address` | Complete street address and venue location string for offline events. |
| `items[].hosts[].name` | Display name of the event host. |
| `has_more` | Boolean indicating if additional events are available on subsequent pages. |

### Notes

- Pagination is controlled using the continuation token and the limit parameter.
- The place_api_id parameter requires a Luma place identifier (e.g. discplace-Izx1rQVSh8njYpP), which can be discovered using [luma/list-discover-places](list-discover-places.md).
- Category filtering uses lowercase slugs such as 'ai', 'tech', 'crypto', or 'climate'.
- Data comes from Luma and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/luma/discover-events.json`](../../../catalog/models/luma/discover-events.json) · Store page: https://www.sandbase.ai/model/luma/discover-events
