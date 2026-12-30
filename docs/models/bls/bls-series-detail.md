# BLS labor statistics Bls Series Detail API: pricing, parameters and code examples

`bls/bls-series-detail` · data API · BLS labor statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bls-labor-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bls%2Fbls-series-detail#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To learn what a series id means (its labels) without an API key, or to read history older than the API's 10-year window.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-series-detail#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bls%2Fbls-series-detail#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bls/bls-series-detail", "series_id": "CUUR0000SAF1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bls/bls-series-detail', {'series_id': 'CUUR0000SAF1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bls/bls-series-detail", {
  "series_id": "CUUR0000SAF1"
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
	result, err := c.Run(ctx, "bls/bls-series-detail", sandbase.Params{
		"series_id": "CUUR0000SAF1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bls/bls-series-detail` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `end_year` | number |  | Last year of the table; requires start_year.  |
| `all_years` | boolean |  | Return the whole published history instead of the latest 10 years. Not combined with start_year/end_year.  |
| `series_id` | string | yes | BLS series id (LNS14000000, CUUR0000SA0, CES0000000001, LAUST060000000000003) or a pasted https://data.bls.gov/timeseries/<id> URL.  |
| `start_year` | number |  | First year of the table; requires end_year.  |

## Details

This API retrieves metadata catalog labels and historical observation data for a specific Bureau of Labor Statistics (BLS) series ID. It requires a `series_id` or series URL and can optionally take date range parameters such as `start_year` and `end_year` or `all_years`. The response contains survey descriptions, seasonal adjustment indicators, and periodic numeric values alongside original footnotes.

### Use cases

- Look up official survey labels, item categories, and adjustment statuses for an unfamiliar BLS series ID.
- Retrieve the entire historical time series of a labor or price metric by setting `all_years` to true.
- Extract specific historical date ranges for inflation or employment metrics without querying an entire dataset.
- Capture raw numeric values and specific reporting footnote markers for statistical compliance audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bls/bls-series-detail" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"series_id": "CUUR0000SAF1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `all_years` | boolean | No | Return the whole published history instead of the latest 10 years. Not combined with start_year/end_year. |
| `end_year` | number | No | Last year of the table; requires start_year. |
| `series_id` | string | Yes | BLS series id (LNS14000000, CUUR0000SA0, CES0000000001, LAUST060000000000003) or a pasted https://data.bls.gov/timeseries/<id> URL. |
| `start_year` | number | No | First year of the table; requires end_year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog": [
    {
      "label": "Series Id",
      "value": "CUUR0000SAF1"
    }
  ],
  "columns": [
    "Jan"
  ],
  "count": 152,
  "first_year": 2016,
  "footnotes": [
    {
      "code": "X",
      "text": "Data unavailable due to the 2025 lapse in appropriations"
    }
  ],
  "last_year": 2026,
  "observations": [
    {
      "footnote_codes": [],
      "period": "M01",
      "period_label": "Jan",
      "raw_value": "248.631",
      "value": 248.631,
      "year": 2016
    }
  ],
  "observed_at_ms": 1798474740083,
  "seasonally_adjusted": false,
  "series_id": "CUUR0000SAF1",
  "source_url": "https://data.bls.gov/timeseries/CUUR0000SAF1",
  "survey_name": "Consumer Price Index for All Urban Consumers (CPI-U)",
  "title": "Food in U.S. city average, all urban consumers, not seasonally adjusted"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `series_id` | The unique BLS time-series identifier used to locate the dataset. |
| `survey_name` | The formal name of the BLS survey associated with the series, such as the Consumer Price Index. |
| `catalog[].label` | The descriptive metadata key for the series catalog attribute, such as 'Adjustment' or 'Series Title'. |
| `catalog[].value` | The corresponding descriptive metadata string for the catalog attribute. |
| `count` | The total number of observation records returned in the dataset. |
| `observations[].period` | The standardized time period code for the observation, such as 'M01' for January. |
| `observations[].value` | The reported numeric measurement for the given period as a float. |
| `observations[].raw_value` | The exact original string representation of the observation value, preserving footnote symbols. |
| `footnotes[].code` | The one-letter code identifying a specific reporting condition or anomaly in the data. |
| `seasonally_adjusted` | A boolean indicating whether the series has been adjusted for seasonal variations. |

### Notes

- If neither `start_year`/`end_year` nor `all_years` is provided, the API defaults to returning the latest 10 years of data.
- The `start_year` and `end_year` parameters must be supplied together and cannot be combined with `all_years`.
- The `series_id` parameter accepts standard alphanumeric series IDs (like 'CUUR0000SAF1') or full 'https://data.bls.gov/timeseries/' URLs.
- To fetch multiple series simultaneously rather than inspecting a single series, use [bls/bls-series](bls-series.md).
- Data comes from BLS labor statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bls/bls-series-detail.json`](../../../catalog/models/bls/bls-series-detail.json) · Store page: https://www.sandbase.ai/model/bls/bls-series-detail
