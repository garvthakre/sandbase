# Federal Reserve Board Data Series API: pricing, parameters and code examples

`federalreserve/data-series` · data API · Federal Reserve Board · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-reserve-board.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=federalreserve%2Fdata-series#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull Federal Reserve statistical release data (H.15 interest rates, H.10 exchange rates, G.19 consumer credit, Z.1 financial accounts...) as numbers rather than scraping the release tables.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fdata-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=federalreserve%2Fdata-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "federalreserve/data-series", "rel": "H10", "series": "122e3bcb627e8e53f1bf72a1a09cfb81"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('federalreserve/data-series', {'rel': 'H10', 'series': '122e3bcb627e8e53f1bf72a1a09cfb81'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("federalreserve/data-series", {
  "rel": "H10",
  "series": "122e3bcb627e8e53f1bf72a1a09cfb81"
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
	result, err := c.Run(ctx, "federalreserve/data-series", sandbase.Params{
		"rel": "H10",
		"series": "122e3bcb627e8e53f1bf72a1a09cfb81",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/federalreserve/data-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string |  | Latest period, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `rel` | string | yes | Release code as in the Data Download Program: H15, H10, G19, G17, H3, H8, Z1, ... (case-insensitive). Pattern: ^[A-Za-z0-9]+$.  |
| `from` | string |  | Earliest period, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `series` | string | yes | 32-hex package id from the chooser's download link (`Output.aspx?...&series=<id>`). Pattern: ^[0-9a-fA-F]{32}$.  |
| `lastobs` | number |  | Return only the last N observations (mutually exclusive with from/to).  |

## Details

This API retrieves observation data and metadata for Federal Reserve Board statistical release packages from the Data Download Program (DDP). Requests require a statistical release code like H10 or H15 alongside a 32-character hexadecimal package ID. Output includes release-level metadata, series descriptions, units, multipliers, and observation values filtered by date or recent count.

### Use cases

- Track daily foreign exchange rates and nominal dollar indexes from the H.10 release.
- Monitor historical changes in selected interest rates and Treasury yields using the H.15 release.
- Ingest consumer credit and financing statistics programmatically from the G.19 release into data pipelines.
- Extract financial accounts data from the Z.1 release across custom date windows for economic research.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/federalreserve/data-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"lastobs": 5, "rel": "H10", "series": "122e3bcb627e8e53f1bf72a1a09cfb81"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `from` | string | No | Earliest period, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `lastobs` | number | No | Return only the last N observations (mutually exclusive with from/to). |
| `rel` | string | Yes | Release code as in the Data Download Program: H15, H10, G19, G17, H3, H8, Z1, ... (case-insensitive). Pattern: ^[A-Za-z0-9]+$. |
| `series` | string | Yes | 32-hex package id from the chooser's download link (`Output.aspx?...&series=<id>`). Pattern: ^[0-9a-fA-F]{32}$. |
| `to` | string | No | Latest period, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "first_period": "2026-12-14",
  "last_period": "2026-12-18",
  "observed_at_ms": 1798477761383,
  "package": "122e3bcb627e8e53f1bf72a1a09cfb81",
  "period_count": 5,
  "rel": "H10",
  "series": [
    {
      "code": "JRXWTFB_N.B",
      "currency": null,
      "description": "Broad Dollar Index -- Nominal, Daily",
      "id": "H10/H10/JRXWTFB_N.B",
      "multiplier": "1",
      "observations": [
        {
          "flag": null,
          "period": "2026-12-14",
          "value": 125.5745
        }
      ],
      "unit": "Index:_1997_Jan_100"
    }
  ],
  "source_url": "https://www.federalreserve.gov/datadownload/Output.aspx?rel=H10&series=122e3bcb627e8e53f1bf72a1a09cfb81&lastobs=5&from=&to=&filetype=csv&label=include&layout..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `package` | The 32-character hexadecimal identifier of the downloaded statistical release package. |
| `period_count` | Total count of distinct observation periods included in the returned series. |
| `first_period` | The earliest date observed in the payload, formatted as YYYY-MM-DD. |
| `last_period` | The latest date observed in the payload, formatted as YYYY-MM-DD. |
| `series[].id` | The full unique identifier of the statistical data series, such as H10/H10/JRXWTFB_N.B. |
| `series[].description` | Text description defining the series metric and frequency. |
| `series[].unit` | Measurement unit of the series data, such as index base or currency. |
| `series[].observations[].period` | The specific observation date for the data point, formatted as YYYY-MM-DD. |
| `series[].observations[].value` | The numeric value recorded for the period, or null when flagged with non-numeric indicators. |
| `series[].observations[].flag` | Data condition flag such as ND, NA, or NC when data is missing or uncollected, otherwise null. |

### Notes

- Filtering supports either a recent count using `lastobs` or an explicit date window via `from` and `to` (formatted as YYYY-MM-DD), but these methods are mutually exclusive.
- When observation points contain missing data flags like ND, NA, or NC, the `value` field returns as null and the indicator appears in the `flag` field.
- An unrecognized package hash in the `series` parameter will result in a `not_found` error response.
- To track release publication schedules alongside raw series data, check the [federalreserve/calendar](calendar.md) endpoint.
- Data comes from Federal Reserve Board and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/federalreserve/data-series.json`](../../../catalog/models/federalreserve/data-series.json) · Store page: https://www.sandbase.ai/model/federalreserve/data-series
