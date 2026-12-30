# TodayTix Search Shows API: pricing, parameters and code examples

`todaytix/search-shows` · data API · TodayTix · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/todaytix.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=todaytix%2Fsearch-shows#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find shows by city, keyword or date, then pass a show id to show or showtimes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=todaytix%2Fsearch-shows#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=todaytix%2Fsearch-shows#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "todaytix/search-shows", "location_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('todaytix/search-shows', {'location_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("todaytix/search-shows", {
  "location_id": 10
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
	result, err := c.Run(ctx, "todaytix/search-shows", sandbase.Params{
		"location_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/todaytix/search-shows` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | Only shows with a performance on this local date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `limit` | number |  | Shows per page.  |
| `query` | string |  | Keyword matched against show names (e.g. `hamilton`). Omit to browse the whole city.  |
| `offset` | number |  | 0-based offset; use next_offset from the previous page.  |
| `sort_by` | string |  | `price` (lowest regular price) or `recent_views` (recently viewed); omitted, the site orders by popularity.  |
| `timezone` | string |  | IANA timezone the `date` is in. Defaults to the city's timezone for the known location ids; required with `date` for any other id.  |
| `max_price` | number |  | Only shows whose lowest regular price is at most this amount in the city's currency.  |
| `sort_order` | string |  | Direction for sort_by; the site's default when omitted.  |
| `location_id` | number | yes | TodayTix city id from locations (1 New York, 2 London, 3 Chicago, 4 SF Bay Area, 5 Los Angeles, 6 Washington DC, 7 Boston, 17 Sydney, 18 Melbourne, 19 Brisbane, 93 Perth, 95 Adelaide).  |

## Details

Returns a list of theatrical and event show summaries for a specified city. Accepts a location ID alongside optional filters for keyword search, performance date, maximum ticket price, and sort order. Output includes pagination metadata and show summaries that can be referenced against individual show endpoints.

### Use cases

- Discover active stage productions running in a specific metropolitan area.
- Search for theater productions by title keyword to obtain their unique show IDs.
- Filter shows that have performances scheduled on a target calendar date.
- Browse productions whose lowest standard ticket price falls below a specified budget.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/todaytix/search-shows" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"location_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date` | string | No | Only shows with a performance on this local date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `limit` | number | No | Shows per page. |
| `location_id` | number | Yes | TodayTix city id from locations (1 New York, 2 London, 3 Chicago, 4 SF Bay Area, 5 Los Angeles, 6 Washington DC, 7 Boston, 17 Sydney, 18 Melbourne, 19 Brisbane, 93 Perth, 95 Adelaide). |
| `max_price` | number | No | Only shows whose lowest regular price is at most this amount in the city's currency. |
| `offset` | number | No | 0-based offset; use next_offset from the previous page. |
| `query` | string | No | Keyword matched against show names (e.g. `hamilton`). Omit to browse the whole city. |
| `sort_by` | string | No | `price` (lowest regular price) or `recent_views` (recently viewed); omitted, the site orders by popularity. |
| `sort_order` | string | No | Direction for sort_by; the site's default when omitted. |
| `timezone` | string | No | IANA timezone the `date` is in. Defaults to the city's timezone for the known location ids; required with `date` for any other id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currency": null,
  "date": null,
  "limit": 20,
  "location_id": 10,
  "max_price": null,
  "next_offset": null,
  "observed_at_ms": 1798473151729,
  "offset": 0,
  "query": null,
  "returned": 0,
  "shows": [],
  "sort_by": null,
  "sort_order": null,
  "source_url": "https://api.todaytix.com/api/v2/shows?fieldset=SHOW_SUMMARY&location=10&limit=20&offset=0&includeAggregations=false",
  "timezone": null,
  "total": 0
}
```

### Response fields

| Field | Meaning |
|---|---|
| `shows` | List of show summary objects matching the search and filter criteria. |
| `total` | Total count of shows matching the query across all pages. |
| `returned` | Number of show records included in the current response page. |
| `limit` | Maximum number of shows requested for the response page. |
| `offset` | Zero-based starting index for the current page. |
| `next_offset` | Offset value to pass in the next request to fetch the next page, or null if no further results remain. |
| `location_id` | Numerical identifier for the TodayTix market or city searched. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the search results were generated. |

### Notes

- Valid `location_id` values can be discovered using [todaytix/locations](locations.md).
- Pagination uses zero-based `offset` and `limit` parameters; continue fetching by passing the returned `next_offset` until it is null.
- When filtering by `date`, provide the date as `YYYY-MM-DD` and supply an IANA `timezone` string if using a non-standard city ID.
- Pass a discovered show ID to [todaytix/show](show.md) for complete event metadata or to [todaytix/showtimes](showtimes.md) for performance schedules.
- Data comes from TodayTix and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/todaytix/search-shows.json`](../../../catalog/models/todaytix/search-shows.json) · Store page: https://www.sandbase.ai/model/todaytix/search-shows
