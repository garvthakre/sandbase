# ONS Observation API: pricing, parameters and code examples

`ons-gov-uk/observation` · data API · ONS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ons.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ons-gov-uk%2Fobservation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

"UK CPI annual inflation rate for August 2026" -> cdid D7G7, dataset_id MM23, year 2026, month August.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fobservation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ons-gov-uk%2Fobservation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ons-gov-uk/observation", "year": 2026}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ons-gov-uk/observation', {'year': 2026})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ons-gov-uk/observation", {
  "year": 2026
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
	result, err := c.Run(ctx, "ons-gov-uk/observation", sandbase.Params{
		"year": 2026,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ons-gov-uk/observation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `uri` | string |  | Website path or URL of the series page; skips the lookup.  |
| `cdid` | string |  | Series code, e.g. D7G7. Required unless `uri` is given. Pattern: ^[A-Za-z0-9]{2,8}$.  |
| `year` | number | yes | Year.  |
| `month` | string |  | Month name ("August"), abbreviation ("Aug") or number 1-12. Omit with `quarter` for a quarterly value; omit both for the annual value.  |
| `quarter` | string |  | "Q3" or 3.  |
| `dataset_id` | string |  | Dataset code, e.g. MM23. Pattern: ^[A-Za-z0-9]{2,12}$.  |

## Details

This API retrieves a single observation value from an Office for National Statistics (ONS) time series for a specified year, quarter, or month. It requires a series code (`cdid`) and dataset code (`dataset_id`), or a direct page `uri`, along with the target `year`. Supplying a `month` or `quarter` targets a sub-annual frequency, while omitting both returns the full-year figure.

### Use cases

- Fetching the UK CPI annual inflation rate for a specific month.
- Looking up quarterly UK GDP growth figures for a given year.
- Retrieving the annual unemployment rate for a past calendar year.
- Checking the next scheduled release date and latest published value for a given economic indicator.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ons-gov-uk/observation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cdid": "D7G7", "dataset_id": "MM23", "month": "August", "year": 2026}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cdid` | string | No | Series code, e.g. D7G7. Required unless `uri` is given. Pattern: ^[A-Za-z0-9]{2,8}$. |
| `dataset_id` | string | No | Dataset code, e.g. MM23. Pattern: ^[A-Za-z0-9]{2,12}$. |
| `month` | string | No | Month name ("August"), abbreviation ("Aug") or number 1-12. Omit with `quarter` for a quarterly value; omit both for the annual value. |
| `quarter` | string | No | "Q3" or 3. |
| `uri` | string | No | Website path or URL of the series page; skips the lookup. |
| `year` | number | Yes | Year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cdid": "D7G7",
  "dataset_id": "MM23",
  "frequency": "month",
  "key_note": "Change over 12 months",
  "latest": {
    "date": "2026 NOV",
    "value": "3.6"
  },
  "next_release": "20 January 2027",
  "observed_at_ms": 1798477831431,
  "period": {
    "date": "2026 AUG",
    "month": "August",
    "quarter": null,
    "year": 2026
  },
  "pre_unit": "",
  "release_date": "2026-12-16T00:00:00.000Z",
  "source_url": "https://www.ons.gov.uk/economy/inflationandpriceindices/timeseries/d7g7/mm23/data",
  "title": "CPI ANNUAL RATE 00: ALL ITEMS 2015=100",
  "unit": "%",
  "update_date": "2026-09-15T23:00:00.000Z",
  "uri": "/economy/inflationandpriceindices/timeseries/d7g7/mm23",
  "url": "https://www.ons.gov.uk/economy/inflationandpriceindices/timeseries/d7g7/mm23",
  "value": "3.1",
  "value_number": 3.1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cdid` | The series code that uniquely identifies the indicator within the dataset. |
| `value_number` | The observation's metric value expressed as a numeric float. |
| `value` | The observation's metric value formatted as a string. |
| `unit` | The unit of measurement applied to the value, such as %. |
| `period.date` | The text representation of the requested observation period, such as 2026 AUG. |
| `latest.value` | The value of the most recently published observation in this time series. |
| `next_release` | The date when the next update to this time series is scheduled to be published. |
| `release_date` | ISO 8601 timestamp indicating when the current observation data was released. |

### Notes

- To specify periods, pass `month` as a full name, three-letter abbreviation, or integer (1–12), or pass `quarter` as 'Q1'–'Q4' or integers 1–4; leave both blank for annual data.
- If the requested period has not yet been published or does not exist in the series, the API returns a not_found response indicating the latest available period.
- You can discover series codes by using [ons-gov-uk/search](search.md) or retrieve multiple observations at once via [ons-gov-uk/timeseries](timeseries.md).
- Data comes from ONS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ons-gov-uk/observation.json`](../../../catalog/models/ons-gov-uk/observation.json) · Store page: https://www.sandbase.ai/model/ons-gov-uk/observation
