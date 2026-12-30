# Carbon Arc Discovery Get Insights From Entity API: pricing, parameters and code examples

`carbon-arc/discovery-get-insights-from-entity` · data API · Carbon Arc · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carbon-arc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carbon-arc%2Fdiscovery-get-insights-from-entity#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

List all Carbon Arc insights (metrics/datasets) available for a specific entity (0 credits).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fdiscovery-get-insights-from-entity#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fdiscovery-get-insights-from-entity#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carbon-arc/discovery-get-insights-from-entity", "entity_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carbon-arc/discovery-get-insights-from-entity', {'entity_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carbon-arc/discovery-get-insights-from-entity", {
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
	result, err := c.Run(ctx, "carbon-arc/discovery-get-insights-from-entity", sandbase.Params{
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

Same call via the path form: `POST /v1/api/carbon-arc/discovery-get-insights-from-entity` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of insights to return  |
| `entity_id` | number | yes | Unique entity identifier (carc_id) from discovery/search_entities.  |
| `entity_representation` | string |  | Entity type/category from discovery/search_entities. Defaults to 'company'. Common values: company, retailer, product, service, ticker, category, state, country, city, app, website, platform, transcript, secfiling10k,…  |

## Details

This API returns the list of available metrics and datasets (insights) associated with a given entity. It requires a numeric entity ID and accepts an optional entity representation type and result limit. You can use it to determine which data series are available for a specific company, retailer, product, or geographic entity before querying them.

### Use cases

- Identify available consumer transaction and sales metrics for a specific retail brand.
- Verify whether foot traffic or demographic datasets exist for a target company ID.
- Find available state- or city-level metrics by querying geographic entity representations.
- Discover product-level performance datasets associated with a parent manufacturer.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carbon-arc/discovery-get-insights-from-entity" \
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
| `limit` | number | No | Maximum number of insights to return |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [],
  "metadata": {
    "follow_up": {
      "message": "No insights found for entity_id=10 with representation 'company'. The entity may not exist or may not have data for this representation. Use search_entities ...",
      "suggestions": [
        {
          "arguments": {
            "query": "<entity name from user's original question>"
          },
          "description": "Search by entity name to find the correct entity_id and entity_representation",
          "tool_name": "search_entities"
        }
      ]
    },
    "message": "No insights found for entity_id=10 with representation='company'. Verify the entity exists using search_entities."
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data` | List of insight records returned for the specified entity. |
| `metadata` | Diagnostic and contextual metadata about the query execution and results. |
| `metadata.message` | Status message explaining the lookup outcome or why no insights were matched. |
| `metadata.follow_up` | Object providing troubleshooting advice and recommended tool calls when no data is returned. |
| `metadata.follow_up.message` | Detailed text describing why the entity search failed and what query to attempt next. |
| `metadata.follow_up.suggestions[]` | List of suggested API or tool actions to help locate the correct entity. |
| `metadata.follow_up.suggestions[].tool_name` | Identifier of the suggested tool or endpoint to run, such as an entity search tool. |
| `metadata.follow_up.suggestions[].description` | Explanation of the purpose of the suggested action. |
| `metadata.follow_up.suggestions[].arguments` | Key-value mapping of parameters recommended for executing the suggested tool. |
| `metadata.follow_up.suggestions[].arguments.query` | Suggested entity name or search string to supply to the search tool. |

### Notes

- The required `entity_id` is a numeric identifier (carc_id), typically retrieved via an initial entity search.
- `entity_representation` defaults to 'company' but can be set to types such as 'retailer', 'product', 'ticker', or 'state'.
- When an entity has no matching metrics under the selected representation, `data` returns an empty array alongside remediation hints in `metadata.follow_up`.
- Related entities and metric frameworks can also be explored via [carbon-arc/discovery-data-library](discovery-data-library.md) or [carbon-arc/events-get-events-from-entity](events-get-events-from-entity.md).
- Data comes from Carbon Arc and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carbon-arc/discovery-get-insights-from-entity.json`](../../../catalog/models/carbon-arc/discovery-get-insights-from-entity.json) · Store page: https://www.sandbase.ai/model/carbon-arc/discovery-get-insights-from-entity
