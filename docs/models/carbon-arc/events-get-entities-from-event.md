# Carbon Arc Events Get Entities From Event API: pricing, parameters and code examples

`carbon-arc/events-get-entities-from-event` · data API · Carbon Arc · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carbon-arc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carbon-arc%2Fevents-get-entities-from-event#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Get entities linked to a specific parent event, such as companies for a corporate filing (0 credits).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fevents-get-entities-from-event#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fevents-get-entities-from-event#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carbon-arc/events-get-entities-from-event", "event_id": 10, "event_type": "Calendar Events"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carbon-arc/events-get-entities-from-event', {'event_id': 10, 'event_type': 'Calendar Events'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carbon-arc/events-get-entities-from-event", {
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
	result, err := c.Run(ctx, "carbon-arc/events-get-entities-from-event", sandbase.Params{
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

Same call via the path form: `POST /v1/api/carbon-arc/events-get-entities-from-event` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of entities to return  |
| `event_id` | number | yes | Unique event identifier (carc_id) from events/search_events.  |
| `event_type` | string | yes | Event type from events/search_events. Valid values: 'Calendar Events', 'Corporate Events', 'Entity Events', 'Industry Events', 'Macro Event'.  |
| `entity_representation` | string |  | Entity type/category to filter entities linked to the event. Defaults to 'company'. Common values: company, retailer, product, service, ticker, category, state, country, city, app, website, platform, transcript,…  |

## Details

This API retrieves entities associated with a specific event, such as companies, products, tickers, or geographic locations. It requires an event identifier and an event type, with optional filtering by entity representation category and result count limits.

### Use cases

- Identify companies or tickers linked to a specific corporate event or filing.
- Find products or services launched or featured in an industry event.
- Map geographic entities like cities, states, or countries tied to macro events.
- Retrieve news articles or regulatory filings associated with a corporate disclosure.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carbon-arc/events-get-entities-from-event" \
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
| `entity_representation` | string | No | Entity type/category to filter entities linked to the event. Defaults to 'company'. Common values: company, retailer, product, service, ticker, category, state, country, city, app, website, platform, transcript, secfiling10k, secfiling10q, newsarticle. |
| `limit` | number | No | Maximum number of entities to return |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [],
  "metadata": {
    "follow_up": {
      "message": "No entities found for event_id=10 with event_type='Calendar Events' and entity_representation='company'. Try a different entity_representation or use search_...",
      "suggestions": [
        {
          "arguments": {
            "event_id": 10,
            "event_type": "Calendar Events"
          },
          "description": "Get insights for this event to explore available data",
          "tool_name": "get_insights_from_event"
        }
      ]
    },
    "message": "No entities found for event_id=10 with event_type='Calendar Events' and entity_representation='company'.",
    "queue_wait_seconds": 0
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data` | List containing the entity records linked to the specified event. |
| `metadata` | Object containing execution status, diagnostic messages, and next-step recommendations. |
| `metadata.message` | Status message summarizing the result of the entity lookup. |
| `metadata.queue_wait_seconds` | Elapsed time spent waiting in the processing queue in seconds. |
| `metadata.follow_up` | Object providing troubleshooting advice and suggested alternate calls when queries yield empty results. |
| `metadata.follow_up.message` | Detailed guidance explaining why no entities matched and suggesting parameter adjustments. |
| `metadata.follow_up.suggestions[]` | List of alternative tool calls or endpoints recommended for further exploration. |
| `metadata.follow_up.suggestions[].tool_name` | Identifier of the suggested endpoint or tool to execute next. |
| `metadata.follow_up.suggestions[].description` | Summary of what information the suggested tool returns. |
| `metadata.follow_up.suggestions[].arguments` | Key-value object containing the recommended input parameters for the suggested tool. |

### Notes

- Valid values for `event_type` are 'Calendar Events', 'Corporate Events', 'Entity Events', 'Industry Events', and 'Macro Event'.
- The `entity_representation` parameter defaults to 'company', but can be set to categories such as 'ticker', 'retailer', 'product', 'category', 'state', or 'secfiling10k'.
- If no entities match the given event and representation, `data` is empty and `metadata.follow_up.suggestions` provides alternate queries, such as calling [carbon-arc/events-get-insights-from-event](events-get-insights-from-event.md).
- Data comes from Carbon Arc and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carbon-arc/events-get-entities-from-event.json`](../../../catalog/models/carbon-arc/events-get-entities-from-event.json) · Store page: https://www.sandbase.ai/model/carbon-arc/events-get-entities-from-event
