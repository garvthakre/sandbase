# Carbon Arc Events Get Events From Entity API: pricing, parameters and code examples

`carbon-arc/events-get-events-from-entity` · data API · Carbon Arc · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carbon-arc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carbon-arc%2Fevents-get-events-from-entity#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Get events linked to a specific entity through shared insights (0 credits).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fevents-get-events-from-entity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fevents-get-events-from-entity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carbon-arc/events-get-events-from-entity", "entity_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carbon-arc/events-get-events-from-entity', {'entity_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carbon-arc/events-get-events-from-entity", {
  "entity_id": 10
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
	result, err := c.Run(ctx, "carbon-arc/events-get-events-from-entity", sandbase.Params{
		"entity_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carbon-arc/events-get-events-from-entity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of events to return  |
| `entity_id` | number | yes | Unique entity identifier (carc_id) from discovery/search_entities.  |
| `event_type` | string |  | Optional filter by event type. Valid values: 'Calendar Events', 'Corporate Events', 'Entity Events', 'Industry Events', 'Macro Event'.  |
| `entity_representation` | string |  | Entity type/category from discovery/search_entities. Defaults to 'company'. Common values: company, retailer, product, service, ticker, category, state, country, city, app, website, platform, transcript, secfiling10k,…  |

## Details

This API returns events linked to a specific entity via shared insights. It requires an entity_id and accepts an optional entity_representation to define the entity type, such as company, retailer, or product. Callers can also restrict the output by event_type and set a maximum record count using limit.

### Use cases

- Retrieve corporate or calendar events tied to a specific company ID.
- Filter macroeconomic or industry-wide events linked to a market sector or geographic region.
- Audit historical and upcoming event timelines associated with specific retail brands.
- Identify corporate actions linked to SEC filing entities or conference transcripts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carbon-arc/events-get-events-from-entity" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"entity_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `entity_id` | number | Yes | Unique entity identifier (carc_id) from discovery/search_entities. |
| `entity_representation` | string | No | Entity type/category from discovery/search_entities. Defaults to 'company'. Common values: company, retailer, product, service, ticker, category, state, country, city, app, website, platform, transcript, secfiling10k, secfiling10q, newsarticle. |
| `limit` | number | No | Maximum number of events to return |
| `event_type` | string | No | Optional filter by event type. Valid values: 'Calendar Events', 'Corporate Events', 'Entity Events', 'Industry Events', 'Macro Event'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [],
  "metadata": {
    "follow_up": {
      "message": "No events found for entity_id=10 with entity_representation='company'. Try a different entity_representation or use search_entities to verify the entity.",
      "suggestions": [
        {
          "arguments": {
            "entity_id": 10,
            "entity_representation": "company"
          },
          "description": "Get insights for this entity to explore available data",
          "tool_name": "get_insights_from_entity"
        }
      ]
    },
    "message": "No events found for entity_id=10 with entity_representation='company'.",
    "queue_wait_seconds": 0
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data` | List of event records associated with the specified entity. |
| `metadata.message` | Summary status message describing the result of the query. |
| `metadata.queue_wait_seconds` | Time spent in the request queue before processing, measured in seconds. |
| `metadata.follow_up.message` | Guidance explaining why data was not returned and recommending parameter adjustments. |
| `metadata.follow_up.suggestions[]` | List of suggested alternative queries or subsequent tool operations. |
| `metadata.follow_up.suggestions[].tool_name` | Name of the recommended endpoint or tool to call next. |
| `metadata.follow_up.suggestions[].description` | Explanation of what the suggested follow-up operation checks or retrieves. |
| `metadata.follow_up.suggestions[].arguments` | Key-value map of suggested parameter values for the follow-up operation. |

### Notes

- The parameter entity_representation defaults to 'company'; provide specific values such as 'retailer', 'product', or 'ticker' for other entity categories.
- Optional event filtering is supported via event_type using exact values: 'Calendar Events', 'Corporate Events', 'Entity Events', 'Industry Events', or 'Macro Event'.
- If an entity yields an empty data array, query [carbon-arc/discovery-get-insights-from-entity](discovery-get-insights-from-entity.md) to check available insights and entity validity.
- Data comes from Carbon Arc and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carbon-arc/events-get-events-from-entity.json`](../../../catalog/models/carbon-arc/events-get-events-from-entity.json) · Store page: https://www.sandbase.ai/model/carbon-arc/events-get-events-from-entity
