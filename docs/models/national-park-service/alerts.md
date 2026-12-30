# National Park Service Alerts API: pricing, parameters and code examples

`national-park-service/alerts` · data API · National Park Service · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-park-service.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=national-park-service%2Falerts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Current NPS alerts for a park or state: closures, cautions, danger notices and park information such as road, trail or campground closures and chain requirements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Falerts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=national-park-service%2Falerts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "national-park-service/alerts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('national-park-service/alerts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("national-park-service/alerts", {});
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
	result, err := c.Run(ctx, "national-park-service/alerts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/national-park-service/alerts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Free-text search term, e.g. waterfall.  |
| `limit` | number |  | Results per page, 1 to 50. Default 10.  |
| `start` | number |  | Zero-based offset of the first result, for paging.  |
| `parkCode` | string |  | Comma-separated NPS park codes, e.g. yose or yose,grca. Find a code with parks/search.  |
| `stateCode` | string |  | Comma-separated two-letter US state codes, e.g. CA or UT,AZ.  |

## Details

Returns active alerts from the National Park Service sorted newest first, covering park closures, hazard warnings, weather delays, and road conditions. Requests can be filtered by park code, two-letter state code, or a free-text search term, or run without parameters to fetch alerts across all parks.

### Use cases

- Displaying active trail and facility closure notices on park detail pages.
- Checking weather delays and winter road chain requirements before traveling.
- Monitoring safety warnings across multiple parks within a specific state.
- Alerting campers about fire restrictions or campground closures alongside reservation data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/national-park-service/alerts" \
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
      "category": "Park Closure",
      "description": "Park buildings are operating on a two-hour weather delay on Monday, December 28, 2026 due to winter weather conditions. The Visitor Center, Engine House No. ...",
      "id": "2D529EC9-3713-4F2F-BAC2-F10267FB10E9",
      "lastIndexedDate": "2026-12-28 00:00:00.0",
      "parkCode": "alpo",
      "relatedRoadEvents": [],
      "title": "Weather Delay on December 28",
      "url": ""
    }
  ],
  "start": 0,
  "total": 637
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total count of active alerts matching the request criteria. |
| `limit` | Maximum number of results returned in the current response page. |
| `start` | Zero-based offset index of the first result in the current page. |
| `results[].id` | Unique alphanumeric identifier for the alert. |
| `results[].title` | Short headline summarizing the alert. |
| `results[].category` | Classification of the alert, such as "Park Closure" or caution notice. |
| `results[].description` | Full text explanation of the situation, affected facilities, and operational adjustments. |
| `results[].parkCode` | Four-letter alphanumeric code identifying the park associated with the alert. |
| `results[].lastIndexedDate` | Timestamp when the alert was last indexed, in YYYY-MM-DD HH:MM:SS.S format. |
| `results[].url` | Web address pointing to additional official information, or an empty string if omitted. |

### Notes

- Pagination uses the `start` offset and `limit` parameter, which accepts values between 1 and 50 (default is 10).
- Both `parkCode` and `stateCode` accept multiple comma-separated values, such as `yose,grca` or `UT,AZ`.
- To look up four-letter park codes for specific locations, use [national-park-service/search](search.md).
- Data comes from National Park Service and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/national-park-service/alerts.json`](../../../catalog/models/national-park-service/alerts.json) · Store page: https://www.sandbase.ai/model/national-park-service/alerts
