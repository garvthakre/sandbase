# Carbon Arc Events Get Insights From Event API: pricing, parameters and code examples

`carbon-arc/events-get-insights-from-event` · data API · Carbon Arc · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carbon-arc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carbon-arc%2Fevents-get-insights-from-event#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Get insights linked to a specific event (0 credits).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fevents-get-insights-from-event#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fevents-get-insights-from-event#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carbon-arc/events-get-insights-from-event", "event_id": 10, "event_type": "Calendar Events"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carbon-arc/events-get-insights-from-event', {'event_id': 10, 'event_type': 'Calendar Events'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carbon-arc/events-get-insights-from-event", {
  "event_id": 10,
  "event_type": "Calendar Events"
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
	result, err := c.Run(ctx, "carbon-arc/events-get-insights-from-event", sandbase.Params{
		"event_id": 10,
		"event_type": "Calendar Events",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carbon-arc/events-get-insights-from-event` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of insights to return  |
| `event_id` | number | yes | Unique event identifier (carc_id) from events/search_events.  |
| `event_type` | string | yes | Event type from events/search_events. Valid values: 'Calendar Events', 'Corporate Events', 'Entity Events', 'Industry Events', 'Macro Event'.  |

## Details

This API retrieves analytical insights associated with a specific event. It requires an event identifier (`event_id`) and an event type (`event_type`), which are typically obtained from an event search query. An optional limit can be provided to control the number of returned records.

### Use cases

- Identify thematic topic categories linked to a particular corporate or calendar event.
- Map specific data signals and metric labels connected to macro events.
- Enrich event intelligence pipelines with structured insight tags.
- Filter and explore relevant analytical dimensions prior to deeper data querying.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carbon-arc/events-get-insights-from-event" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"event_id": 10, "event_type": "Calendar Events"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `event_id` | number | Yes | Unique event identifier (carc_id) from events/search_events. |
| `event_type` | string | Yes | Event type from events/search_events. Valid values: 'Calendar Events', 'Corporate Events', 'Entity Events', 'Industry Events', 'Macro Event'. |
| `limit` | number | No | Maximum number of insights to return |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "insight_id": 161207,
      "insight_label": "Calendar Event Date",
      "topic_label": "Calendar Events / Holidays"
    }
  ],
  "metadata": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data` | Array containing the insight records linked to the specified event. |
| `data[].insight_id` | Unique integer identifier for the specific insight. |
| `data[].insight_label` | Human-readable name or label describing the insight. |
| `data[].topic_label` | Category or taxonomy label categorizing the insight, formatted with hierarchical slash delimiters when applicable. |
| `metadata` | Additional query or response metadata, which is null when no extra metadata is returned. |

### Notes

- `event_type` must be one of the supported strings: 'Calendar Events', 'Corporate Events', 'Entity Events', 'Industry Events', or 'Macro Event'.
- Use the `limit` parameter to specify the maximum number of insight records returned in the response array.
- To extract associated corporate entities instead of data insights for the same event, use [carbon-arc/events-get-entities-from-event](events-get-entities-from-event.md).
- Data comes from Carbon Arc and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carbon-arc/events-get-insights-from-event.json`](../../../catalog/models/carbon-arc/events-get-insights-from-event.json) · Store page: https://www.sandbase.ai/model/carbon-arc/events-get-insights-from-event
