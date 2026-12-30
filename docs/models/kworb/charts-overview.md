# Kworb music charts Overview API: pricing, parameters and code examples

`kworb/charts-overview` · data API · Kworb music charts · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kworb-music-charts.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kworb%2Fcharts-overview#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery: which countries and services have a chart, what code to pass to service_country_chart or spotify_country_chart, and today's number ones at a glance.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kworb%2Fcharts-overview#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kworb%2Fcharts-overview#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kworb/charts-overview"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kworb/charts-overview', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kworb/charts-overview", {});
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
	result, err := c.Run(ctx, "kworb/charts-overview", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kworb/charts-overview` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | Type.  |
| `limit` | number |  | Limit.  |
| `offset` | number |  | Offset.  |
| `country` | string |  | Keep rows whose country name contains this text (case-insensitive) or whose kworb code equals it.  |

## Details

This API returns the current chart overview matrix across all supported countries, identifying the number-one song or album on each music platform alongside kworb's country codes and chart URLs. It accepts optional parameters to filter by country code or name, select chart type (songs or albums), and paginate through rows.

### Use cases

- Discover valid country codes to pass into regional chart endpoints.
- Monitor which track or album currently holds the top position across different streaming services globally.
- Verify which platforms maintain active charts for a specific country.
- Compare platform-specific number-one entries within a single territory.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kworb/charts-overview" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `country` | string | No | Keep rows whose country name contains this text (case-insensitive) or whose kworb code equals it. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `type` | string | No | Type. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_cursor": null,
  "observed_at_ms": 1798441195283,
  "offset": 0,
  "rows": [
    {
      "charts": [
        {
          "country_code": "ww",
          "number_one": "Mariah Carey - All I Want for Christmas Is You",
          "on_kworb": true,
          "service": "iTunes",
          "url": "https://kworb.net/ww/index.html"
        }
      ],
      "country_code": "ww",
      "country_name": "Worldwide",
      "main_country": true
    }
  ],
  "services": [
    "iTunes"
  ],
  "source_url": "https://kworb.net/charts/",
  "total_rows": 170,
  "type": "songs"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds representing when the overview data was recorded. |
| `total_rows` | Total number of country rows available for the current query. |
| `services[]` | Names of the music streaming or download platforms tracked in the matrix. |
| `rows[].country_name` | The common display name of the country or regional grouping. |
| `rows[].country_code` | The primary country identifier code assigned by kworb for the row. |
| `rows[].main_country` | Boolean flag indicating whether the territory is prioritized as a primary market. |
| `rows[].charts[].service` | The music platform associated with this chart entry, such as Spotify or iTunes. |
| `rows[].charts[].number_one` | The artist and title of the top-ranking entry on the service's chart. |
| `rows[].charts[].country_code` | The platform-specific country code string used by this chart. |
| `rows[].charts[].url` | The direct URL to the full chart page on kworb.net. |

### Notes

- The `country` parameter supports case-insensitive substring matches against country names or exact matches against kworb country codes.
- Pagination is handled via standard numeric `limit` and `offset` query parameters.
- The country codes returned in `rows[].charts[].country_code` can be passed to [kworb/service-country-chart](service-country-chart.md) or [kworb/spotify-country-chart](spotify-country-chart.md) to retrieve full rankings.
- Data comes from Kworb music charts and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kworb/charts-overview.json`](../../../catalog/models/kworb/charts-overview.json) · Store page: https://www.sandbase.ai/model/kworb/charts-overview
