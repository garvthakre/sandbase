# ONS Timeseries API: pricing, parameters and code examples

`ons-gov-uk/timeseries` · data API · ONS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ons-gov-uk%2Ftimeseries#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For official UK series values over time: CPI annual rate (D7G7 in MM23), CPI index (D7BT), CPIH (L55O), RPI (CZBH), GDP growth (IHYQ in PN2), unemployment rate (MGSX in LMS).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Ftimeseries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Ftimeseries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ons-gov-uk/timeseries", "cdid": "D7G7", "dataset_id": "MM23"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ons-gov-uk/timeseries', {'cdid': 'D7G7', 'dataset_id': 'MM23'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ons-gov-uk/timeseries", {
  "cdid": "D7G7",
  "dataset_id": "MM23"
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
	result, err := c.Run(ctx, "ons-gov-uk/timeseries", sandbase.Params{
		"cdid": "D7G7",
		"dataset_id": "MM23",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ons-gov-uk/timeseries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `uri` | string |  | Website path or URL of the series page (/economy/inflationandpriceindices/timeseries/d7g7/mm23) as returned by `search`; skips the lookup.  |
| `cdid` | string |  | Series code, e.g. D7G7 (case-insensitive). Required unless `uri` is given. Pattern: ^[A-Za-z0-9]{2,8}$.  |
| `to_year` | number |  | Keep observations up to and including this year.  |
| `frequency` | string |  | Which observation lists to return.  |
| `from_year` | number |  | Keep observations from this year on.  |
| `dataset_id` | string |  | Dataset code, e.g. MM23. Recommended: a CDID can appear in several datasets. Pattern: ^[A-Za-z0-9]{2,12}$.  |

## Details

This API retrieves official UK economic and demographic time series from the Office for National Statistics (ONS), including metadata, release dates, and historical observations broken down by month, quarter, and year. Requests require either a CDID series code or a direct series website path, with an optional dataset identifier to resolve duplicate codes across datasets. You can also filter the returned observations by frequency and restrict them to a specific range of years.

### Use cases

- Track changes in the UK Consumer Prices Index (CPI) or Retail Prices Index (RPI) for inflation monitoring.
- Monitor historical UK quarterly GDP growth rates across multi-decade business cycles.
- Extract official monthly unemployment rates to feed workforce and labor market indicators.
- Automate data refreshes for financial models using the latest values and scheduled next release dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ons-gov-uk/timeseries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cdid": "D7G7", "dataset_id": "MM23"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cdid` | string | No | Series code, e.g. D7G7 (case-insensitive). Required unless `uri` is given. Pattern: ^[A-Za-z0-9]{2,8}$. |
| `dataset_id` | string | No | Dataset code, e.g. MM23. Recommended: a CDID can appear in several datasets. Pattern: ^[A-Za-z0-9]{2,12}$. |
| `frequency` | string | No | Which observation lists to return. |
| `from_year` | number | No | Keep observations from this year on. |
| `to_year` | number | No | Keep observations up to and including this year. |
| `uri` | string | No | Website path or URL of the series page (/economy/inflationandpriceindices/timeseries/d7g7/mm23) as returned by `search`; skips the lookup. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cdid": "D7G7",
  "contact": {
    "email": "cpi@ons.gov.uk",
    "name": "Consumer Price Inflation team",
    "telephone": "Consumer Price Inflation Enquiries: +44 1633 456900. Consumer Price Inflation recorded message (available after 8am on release day): +44 808 196 1267"
  },
  "counts": {
    "months": 455,
    "quarters": 151,
    "years": 37
  },
  "dataset_id": "MM23",
  "dataset_uri": "/economy/inflationandpriceindices/datasets/consumerpriceindices",
  "frequency": "all",
  "from_year": null,
  "key_note": "Change over 12 months",
  "latest": {
    "date": "2026 NOV",
    "value": "3.6",
    "value_number": 3.6
  },
  "months": [
    {
      "date": "1989 JAN",
      "month": "January",
      "quarter": null,
      "update_date": "2015-10-12T23:00:00.000Z",
      "value": "4.9",
      "value_number": 4.9,
      "year": 1989
    }
  ],
  "next_release": "20 January 2027",
  "observed_at_ms": 1798477831271,
  "pre_unit": "",
  "quarters": [
    {
      "date": "1989 Q1",
      "month": null,
      "quarter": "Q1",
      "update_date": "2015-10-12T23:00:00.000Z",
      "value": "5.0",
      "value_number": 5,
      "year": 1989
    }
  ],
  "related_data": [
    "/economy/inflationandpriceindices/timeseries/chzq"
  ],
  "related_datasets": [
    "/economy/inflationandpriceindices/datasets/consumerpriceindices"
  ],
  "related_documents": [
    "/economy/inflationandpriceindices/bulletins/consumerpriceinflation/latest"
  ],
  "release_date": "2026-12-16T00:00:00.000Z",
  "source_url": "https://www.ons.gov.uk/economy/inflationandpriceindices/timeseries/d7g7/mm23/data",
  "title": "CPI ANNUAL RATE 00: ALL ITEMS 2015=100",
  "to_year": null,
  "unit": "%",
  "uri": "/economy/inflationandpriceindices/timeseries/d7g7/mm23",
  "url": "https://www.ons.gov.uk/economy/inflationandpriceindices/timeseries/d7g7/mm23",
  "version_count": 133,
  "years": [
    {
      "date": "1989",
      "month": null,
      "quarter": null,
      "update_date": "2015-10-12T23:00:00.000Z",
      "value": "5.2",
      "value_number": 5.2,
      "year": 1989
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Official label and description of the time series, including index base years or series definition. |
| `unit` | Measurement unit for observation values, such as '%' or index points. |
| `latest.value_number` | Most recent recorded observation parsed as a floating-point numeric value. |
| `release_date` | ISO 8601 timestamp of the current release publication date. |
| `next_release` | Human-readable date indicating when the ONS plans to publish the next update. |
| `months[].date` | Period label for a monthly observation in 'YYYY MMM' format (for example, '1989 JAN'). |
| `months[].value_number` | Parsed numeric value of the monthly observation. |
| `quarters[].quarter` | Quarter identifier for quarterly observations, formatted as Q1, Q2, Q3, or Q4. |
| `years[].year` | Calendar year for an annual observation as a four-digit integer. |

### Notes

- A single `cdid` can appear in multiple ONS datasets; provide `dataset_id` to ensure you retrieve the intended series, or pass the full path in `uri` as found via [ons-gov-uk/search](search.md).
- Observations are provided both as raw strings (`value`) and parsed numbers (`value_number`), across `months`, `quarters`, and `years` arrays depending on the requested `frequency`.
- Filter the returned observation periods without client-side slicing by supplying integer values for `from_year` and `to_year`.
- Data comes from ONS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ons-gov-uk/timeseries.json`](../../../catalog/models/ons-gov-uk/timeseries.json) · Store page: https://www.sandbase.ai/model/ons-gov-uk/timeseries
