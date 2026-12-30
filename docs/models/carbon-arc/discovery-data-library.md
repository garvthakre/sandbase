# Carbon Arc Discovery Data Library API: pricing, parameters and code examples

`carbon-arc/discovery-data-library` · data API · Carbon Arc · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carbon-arc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carbon-arc%2Fdiscovery-data-library#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Search and inspect dataset tearsheets, provenance, and supported breakdowns in the Carbon Arc data library (0 credits).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fdiscovery-data-library#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carbon-arc%2Fdiscovery-data-library#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carbon-arc/discovery-data-library"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carbon-arc/discovery-data-library', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carbon-arc/discovery-data-library", {});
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
	result, err := c.Run(ctx, "carbon-arc/discovery-data-library", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carbon-arc/discovery-data-library` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Free-text search query to find matching datasets. Omit to return the full catalog overview.  |
| `topic_id` | number |  | topic_id from discovery/search_insights to return full dataset provenance for that topic.  |
| `dataset_id` | string |  | tearsheet_name from a discovery/data_library search result to get full provenance for that dataset.  |
| `insight_id` | number |  | insight_id from discovery/search_insights to return full dataset provenance for that insight.  |

## Details

The Carbon Arc Discovery Data Library API provides search and tearsheet inspection for datasets across the catalog. It operates without parameters to return an overview of all accessible datasets, accepts a free-text query to perform semantic keyword searches, or accepts an identifier to output comprehensive dataset-level provenance. Supplying an insight_id, topic_id, or dataset_id triggers describe mode with details like update frequency, coverage, and history.

### Use cases

- List all available datasets in the catalog by passing an empty request body.
- Search for relevant datasets using natural language keywords such as foot traffic or job listings.
- Inspect detailed tearsheet provenance and update cadence by passing a tearsheet name into dataset_id.
- Look up underlying dataset specifications directly from an insight ID identified via other discovery endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carbon-arc/discovery-data-library" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Free-text search query to find matching datasets. Omit to return the full catalog overview. |
| `insight_id` | number | No | insight_id from discovery/search_insights to return full dataset provenance for that insight. |
| `topic_id` | number | No | topic_id from discovery/search_insights to return full dataset provenance for that topic. |
| `dataset_id` | string | No | tearsheet_name from a discovery/data_library search result to get full provenance for that dataset. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "ecosystem": "webcontent",
      "frequency": "Daily",
      "history": "03-2026-Present",
      "overview": "Data sourced from 1800 Contacts covering product, pricing, inventory information",
      "tearsheet_name": "1800 Contacts"
    }
  ],
  "metadata": null,
  "mode": "search"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data` | A list of dataset records matching the query mode or catalog overview. |
| `data[].ecosystem` | The classification or collection domain of the dataset, such as webcontent. |
| `data[].frequency` | The refresh schedule for the dataset, such as Daily or Weekly. |
| `data[].history` | The date range covered by the dataset, formatted as MM-YYYY to Present or an end date. |
| `data[].overview` | A text description outlining the dataset source and the types of information it collects. |
| `data[].tearsheet_name` | The canonical name of the dataset tearsheet, which can be passed back into dataset_id to view full provenance. |
| `metadata` | Supplemental query metadata or null when standard catalog lists are returned. |
| `mode` | The execution mode used for the response, such as search. |

### Notes

- Submit an empty object {} to view the full overview, a query string for keyword search, or one of insight_id, topic_id, or dataset_id for detailed describe mode.
- The tearsheet_name string from search results can be passed directly as dataset_id in subsequent requests to retrieve full provenance.
- To map insights back to specific corporate entities rather than reviewing dataset provenance, use [carbon-arc/discovery-get-insights-from-entity](discovery-get-insights-from-entity.md).
- Data comes from Carbon Arc and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carbon-arc/discovery-data-library.json`](../../../catalog/models/carbon-arc/discovery-data-library.json) · Store page: https://www.sandbase.ai/model/carbon-arc/discovery-data-library
