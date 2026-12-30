# Our World in Data Get Chart Metadata API: pricing, parameters and code examples

`ourworldindata/get-chart-metadata` · data API · Our World in Data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/our-world-in-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ourworldindata%2Fget-chart-metadata#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking exact measurement units, timespans, citations, and column definitions for an OWID Grapher chart.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ourworldindata%2Fget-chart-metadata#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ourworldindata%2Fget-chart-metadata#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ourworldindata/get-chart-metadata", "slug": "annual-co2-emissions-per-country"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ourworldindata/get-chart-metadata', {'slug': 'annual-co2-emissions-per-country'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ourworldindata/get-chart-metadata", {
  "slug": "annual-co2-emissions-per-country"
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
	result, err := c.Run(ctx, "ourworldindata/get-chart-metadata", sandbase.Params{
		"slug": "annual-co2-emissions-per-country",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ourworldindata/get-chart-metadata` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | OWID Grapher chart slug (e.g. annual-co2-emissions-per-country).  |

## Details

This API returns descriptive metadata for an Our World in Data Grapher chart, including title, subtitle, source citations, default entity selections, and column definitions. It requires a single chart identifier passed via the `slug` parameter.

### Use cases

- Verify the measurement units and historical year coverage before processing raw chart data.
- Extract academic citations and data provider attribution for research and automated reports.
- Retrieve the default country selections to configure identical baseline views in custom visualizations.
- Map column keys to their full titles and short descriptions for automated data ingestion pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ourworldindata/get-chart-metadata" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "annual-co2-emissions-per-country"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | OWID Grapher chart slug (e.g. annual-co2-emissions-per-country). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chart_url": "https://ourworldindata.org/grapher/annual-co2-emissions-per-country",
  "citation": "Global Carbon Budget (2026)",
  "columns": [
    {
      "citation_short": "Global Carbon Budget (2026) – with major processing by Our World in Data",
      "description_short": "Annual total emissions of carbon dioxide (CO₂), excluding land-use change, measured in tonnes.",
      "key": "Annual CO₂ emissions",
      "short_unit": "t",
      "timespan": "1750-2025",
      "title_long": "Annual CO₂ emissions",
      "title_short": "Annual CO₂ emissions",
      "unit": "tonnes"
    }
  ],
  "default_selection": [
    "United States"
  ],
  "slug": "annual-co2-emissions-per-country",
  "source_url": "https://ourworldindata.org/grapher/annual-co2-emissions-per-country.metadata.json",
  "subtitle": "Carbon dioxide (CO₂) emissions from fossil fuels and industry. Land-use change emissions are not included.",
  "title": "Annual CO₂ emissions"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The main display title of the chart. |
| `subtitle` | A short summary explaining the scope, definitions, or data exclusions for the chart. |
| `citation` | The overall source attribution and publication reference for the chart data. |
| `chart_url` | The direct web URL to the interactive chart on ourworldindata.org. |
| `default_selection[]` | Country or entity names enabled by default in the chart display. |
| `columns[].key` | The unique column identifier used to reference this metric in data exports. |
| `columns[].unit` | The full name of the measurement unit, such as "tonnes". |
| `columns[].short_unit` | The abbreviated unit symbol, such as "t". |
| `columns[].timespan` | The earliest and latest years covered by the metric, formatted as a hyphen-separated string. |
| `columns[].citation_short` | A condensed citation identifying the primary data source and processing entity for the column. |

### Notes

- Chart slugs can be discovered using [ourworldindata/search-charts](search-charts.md).
- To retrieve the corresponding data points and time series for the chart, use [ourworldindata/get-chart-data](get-chart-data.md).
- The `slug` parameter is case-sensitive and corresponds to the final path segment of the target OWID Grapher URL.
- Data comes from Our World in Data and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ourworldindata/get-chart-metadata.json`](../../../catalog/models/ourworldindata/get-chart-metadata.json) · Store page: https://www.sandbase.ai/model/ourworldindata/get-chart-metadata
