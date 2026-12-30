# International Labour Organization Search Indicators API: pricing, parameters and code examples

`ilo/search-indicators` · data API · International Labour Organization · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/international-labour-organization.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ilo%2Fsearch-indicators#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering ILOSTAT indicator IDs for unemployment, wages, employment, working hours, labour force participation, or occupational safety.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ilo%2Fsearch-indicators#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ilo%2Fsearch-indicators#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ilo/search-indicators"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ilo/search-indicators', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ilo/search-indicators", {});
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
	result, err := c.Run(ctx, "ilo/search-indicators", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ilo/search-indicators` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum indicators to return (default 20).  |
| `query` | string |  | Optional case-insensitive keywords; every word must appear in the series ID, English name, subject or database (e.g. unemployment rate, monthly earnings, union density).  |
| `offset` | number |  | 0-based pagination offset (default 0).  |
| `frequency` | string |  | Optional frequency filter: A annual, Q quarterly, M monthly. Omit for all frequencies.  |

## Details

This endpoint searches and browses the official ILOSTAT indicator catalogue, returning series names, subjects, available year ranges, and measurement units. It accepts optional keyword queries, reporting frequency filters, and pagination offsets, requiring no mandatory parameters to return results. The returned indicator IDs can be used directly to retrieve statistical data series.

### Use cases

- Find indicator identifiers for national unemployment rates and labour force participation metrics.
- Filter available labour indicators to only those reported on a quarterly or monthly basis.
- Locate specific Sustainable Development Goal (SDG) labour metrics covering social protection and working poverty.
- Check available historical year ranges and units of measurement before fetching time series data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ilo/search-indicators" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `frequency` | string | No | Optional frequency filter: A annual, Q quarterly, M monthly. Omit for all frequencies. |
| `limit` | number | No | Maximum indicators to return (default 20). |
| `offset` | number | No | 0-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive keywords; every word must appear in the series ID, English name, subject or database (e.g. unemployment rate, monthly earnings, union density). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "data_end": 2025,
      "data_start": 2000,
      "database": "SDG Labour Market Indicators (ILOSDG)",
      "frequency": "A",
      "indicator_code": "SDG_0111_SEX_AGE_RT",
      "indicator_id": "SDG_0111_SEX_AGE_RT_A",
      "name": "SDG indicator 1.1.1: Working poverty rate by sex and age (%)",
      "subject": "Working poverty",
      "unit": "%"
    }
  ],
  "source_url": "https://rplumber.ilo.org/metadata/toc/indicator/?lang=en&format=.json",
  "total_matched": 1971
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of indicator metadata objects matching the search criteria. |
| `items[].indicator_id` | Unique series identifier containing the frequency suffix, used as the input identifier for data retrieval. |
| `items[].indicator_code` | Base indicator code excluding the frequency suffix. |
| `items[].name` | Full English title and description of the indicator. |
| `items[].subject` | Labour domain or theme categorization, such as 'Working poverty' or 'Social protection'. |
| `items[].database` | Name of the source database or collection containing the indicator. |
| `items[].frequency` | Data reporting frequency code, such as 'A' for annual, 'Q' for quarterly, or 'M' for monthly. |
| `items[].data_start` | Earliest reference year with available data points. |
| `items[].data_end` | Latest reference year with available data points. |
| `total_matched` | Total count of indicators in the catalogue matching the supplied query and frequency filters. |

### Notes

- Results paginate using the 0-based `offset` parameter and the `limit` parameter, which defaults to 20.
- The `query` parameter matches keywords across the indicator ID, English name, subject, and database name; all words in the query must be present.
- Pass the returned `items[].indicator_id` directly to [ilo/get-indicator-data](get-indicator-data.md) to fetch statistical observations.
- Data comes from International Labour Organization and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ilo/search-indicators.json`](../../../catalog/models/ilo/search-indicators.json) · Store page: https://www.sandbase.ai/model/ilo/search-indicators
