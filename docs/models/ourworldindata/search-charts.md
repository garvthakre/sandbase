# Our World in Data Search Charts API: pricing, parameters and code examples

`ourworldindata/search-charts` · data API · Our World in Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/our-world-in-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ourworldindata%2Fsearch-charts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding the exact Grapher chart slug before retrieving chart metadata or CSV time-series data.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ourworldindata%2Fsearch-charts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ourworldindata%2Fsearch-charts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ourworldindata/search-charts", "query": "climate change"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ourworldindata/search-charts', {'query': 'climate change'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ourworldindata/search-charts", {
  "query": "climate change"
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
	result, err := c.Run(ctx, "ourworldindata/search-charts", sandbase.Params{
		"query": "climate change",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ourworldindata/search-charts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based pagination page (default 0).  |
| `limit` | number |  | Maximum charts to return (default 10).  |
| `query` | string | yes | Search query (e.g. co2 emissions, life expectancy, solar energy).  |

## Details

This API searches Our World in Data Grapher charts using keyword queries and returns matching chart records. It requires a text query and supports optional pagination using limit and page offsets. The returned entries include chart slugs, titles, descriptions, and data source attributions.

### Use cases

- Find exact chart slugs on topics like climate change or life expectancy to query downstream data endpoints.
- Present searchable data charts and source citations within internal research tools.
- Differentiate standard charts from multidimensional views based on chart type.
- Verify the number of available entities and underlying data sources for a topic.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ourworldindata/search-charts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "climate change"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum charts to return (default 10). |
| `page` | number | No | Zero-based pagination page (default 0). |
| `query` | string | Yes | Search query (e.g. co2 emissions, life expectancy, solar energy). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "available_entities_count": 3,
      "slug": "temperature-anomaly",
      "source": "Met Office Hadley Centre – HadCRUT5 (2026)",
      "subtitle": "Temperature anomaly: how much the global average surface temperature over land and oceans differs from the 1861-1890 average, in degrees Celsius.",
      "title": "Temperature change relative to the pre-industrial period",
      "type": "chart",
      "url": "https://ourworldindata.org/grapher/temperature-anomaly"
    }
  ],
  "query": "climate change",
  "source_url": "https://ourworldindata.org/api/search?q=climate+change&type=charts&hitsPerPage=10",
  "total": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of chart search results matching the query. |
| `items[].slug` | Unique string identifier for the chart, used to fetch specific chart data or metadata. |
| `items[].title` | Display title of the chart. |
| `items[].subtitle` | Explanatory description of the metrics and time baselines used in the chart. |
| `items[].source` | Organization names and publication years for the underlying data sources. |
| `items[].type` | Layout classification for the chart visualization, such as chart or multiDimView. |
| `items[].available_entities_count` | Total number of entities or countries tracked in this chart view. |
| `items[].url` | Direct URL to view the interactive chart on ourworldindata.org. |
| `total` | Total number of chart records matching the query. |

### Notes

- Pagination is zero-based via the `page` parameter, and the default batch size is set by `limit` (default 10).
- Use the returned `items[].slug` with [ourworldindata/get-chart-metadata](get-chart-metadata.md) or [ourworldindata/get-chart-data](get-chart-data.md) to fetch full variable definitions and CSV time series.
- Data comes from Our World in Data and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ourworldindata/search-charts.json`](../../../catalog/models/ourworldindata/search-charts.json) · Store page: https://www.sandbase.ai/model/ourworldindata/search-charts
