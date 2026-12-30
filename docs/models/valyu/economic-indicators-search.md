# Valyu Economic Indicators Search API: pricing, parameters and code examples

`valyu/economic-indicators-search` · data API · Valyu · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/valyu.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=valyu%2Feconomic-indicators-search#inspect)

**Price:** variable (reference: $0.1) · **Modes:** sync

Find US Bureau of Labor Statistics series and World Bank indicators in natural language.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.1)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Feconomic-indicators-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=valyu%2Feconomic-indicators-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "valyu/economic-indicators-search", "query": "United States unemployment rate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('valyu/economic-indicators-search', {'query': 'United States unemployment rate'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("valyu/economic-indicators-search", {
  "query": "United States unemployment rate"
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
	result, err := c.Run(ctx, "valyu/economic-indicators-search", sandbase.Params{
		"query": "United States unemployment rate",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/valyu/economic-indicators-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Natural-language search, such as "United States unemployment rate".  |
| `max_num_results` | number |  | How many results to return, 1 to 10. Default 5. The price is the same for any count.  |
| `included_sources` | array |  | Datasets to search, from valyu/valyu-bls, valyu/valyu-worldbank-indicators. Default: all of them.  |

## Details

This API returns macroeconomic time series from the US Bureau of Labor Statistics and the World Bank based on natural-language searches. It requires a query string and accepts optional parameters to limit the result count or filter by data source. Each result includes historical data records, series metadata, and a relevance score.

### Use cases

- Retrieve historical US unemployment figures to evaluate labor market trends.
- Search for World Bank GDP and inflation metrics for international economic comparisons.
- Pull consumer price index series to adjust financial models for inflation.
- Gather employment and wage statistics to feed automated research dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/valyu/economic-indicators-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "United States unemployment rate"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | Yes | Natural-language search, such as "United States unemployment rate". |
| `max_num_results` | number | No | How many results to return, 1 to 10. Default 5. The price is the same for any count. |
| `included_sources` | array<string> | No | Datasets to search, from valyu/valyu-bls, valyu/valyu-worldbank-indicators. Default: all of them. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "query": "United States unemployment rate",
  "results": [
    {
      "content": [
        {
          "date": "2026-11-01",
          "period_info": {
            "period": "M11",
            "period_name": "November",
            "year": 2026
          },
          "value": 4
        }
      ],
      "data_type": "structured",
      "id": "valyu/valyu-bls:bls:LNS14000000:0:2022-01-01:2026-11-01",
      "image_url": null,
      "length": 6445,
      "metadata": {
        "period": {
          "end": "2026",
          "start": "2022"
        },
        "series_info": {
          "count": 58,
          "frequency": "Monthly",
          "series_id": "LNS14000000",
          "title": "Unemployment rate (U-3), SA",
          "units": "Percent"
        },
        "vintage": "latest_revision"
      },
      "relevance_score": 0.97,
      "source": "valyu/valyu-bls",
      "source_type": "data",
      "title": "BLS Unemployment rate (U-3), SA (Percent)",
      "url": "https://data.bls.gov/timeseries/LNS14000000"
    }
  ],
  "results_by_source": {
    "proprietary": 1,
    "web": 0
  },
  "total_characters": 6445
}
```

### Response fields

| Field | Meaning |
|---|---|
| `results[].id` | Unique identifier for the time series containing the source, series code, and covered date range. |
| `results[].title` | Official title of the indicator series, including adjustment status and measurement units. |
| `results[].relevance_score` | Relevance ranking of the result against the search query on a scale up to 1.0. |
| `results[].content[].date` | Observation date for the data point formatted as YYYY-MM-DD. |
| `results[].content[].value` | Recorded numerical value for the indicator at the given period. |
| `results[].content[].period_info.period_name` | Calendar period name for the observation, such as the month or quarter. |
| `results[].metadata.series_info.units` | Unit of measurement applied to the values, such as Percent. |
| `results[].metadata.series_info.frequency` | Reporting frequency of the time series, such as Monthly or Annual. |
| `total_characters` | Total character count across all returned result payloads. |

### Notes

- The `max_num_results` parameter accepts integers from 1 to 10, defaulting to 5.
- Results can be restricted to specific providers by supplying `valyu/valyu-bls` or `valyu/valyu-worldbank-indicators` in `included_sources`.
- Individual result content strings are capped at 25,000 characters.
- To retrieve asset and market data alongside economic series, see [valyu/stocks-search](stocks-search.md) and [valyu/forex-search](forex-search.md).
- Data comes from Valyu and is returned as the source publishes it.

### Pricing

$0.1 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/valyu/economic-indicators-search.json`](../../../catalog/models/valyu/economic-indicators-search.json) · Store page: https://www.sandbase.ai/model/valyu/economic-indicators-search
