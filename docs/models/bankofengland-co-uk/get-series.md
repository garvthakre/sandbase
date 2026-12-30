# Bank of England Statistical Database API Get Series API: pricing, parameters and code examples

`bankofengland-co-uk/get-series` · data API · Bank of England Statistical Database API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bank-of-england-statistical-database-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bankofengland-co-uk%2Fget-series#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Retrieving UK central bank policy rates, exchange rates, money market rates, or gilt yields by BoE series code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bankofengland-co-uk%2Fget-series#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bankofengland-co-uk%2Fget-series#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bankofengland-co-uk/get-series", "date_from": "2026-01-01", "date_to": "2026-01-10", "series_codes": ["IUDBEDR", "XUDLUSS"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bankofengland-co-uk/get-series', {'date_from': '2026-01-01', 'date_to': '2026-01-10', 'series_codes': ['IUDBEDR', 'XUDLUSS']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bankofengland-co-uk/get-series", {
  "date_from": "2026-01-01",
  "date_to": "2026-01-10",
  "series_codes": [
    "IUDBEDR",
    "XUDLUSS"
  ]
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
	result, err := c.Run(ctx, "bankofengland-co-uk/get-series", sandbase.Params{
		"date_from": "2026-01-01",
		"date_to": "2026-01-10",
		"series_codes": []any{"IUDBEDR", "XUDLUSS"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bankofengland-co-uk/get-series` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date_to` | string | yes | End date in ISO format YYYY-MM-DD (e.g. 2026-01-15). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `date_from` | string | yes | Start date in ISO format YYYY-MM-DD (e.g. 2026-01-01). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `series_codes` | array | yes | One to ten BoE IADB series codes (e.g. IUDBEDR, XUDLUSS).  |

## Details

This API retrieves time-series observations from the Bank of England Statistical Database (IADB) for one or more statistical series. It accepts a start date, an end date, and between one and ten series identifier codes. The response provides structured numeric values mapped to each series code across available observation dates in the requested range.

### Use cases

- Tracking historical movements in spot exchange rates such as USD/GBP or EUR/GBP.
- Monitoring official UK policy rates alongside overnight benchmarks like SONIA.
- Analyzing historical UK government bond and gilt yields for financial modeling.
- Feeding daily central bank monetary indicators into automated risk management systems.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bankofengland-co-uk/get-series" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date_from": "2026-01-01", "date_to": "2026-01-10", "series_codes": ["IUDBEDR", "XUDLUSS"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | Yes | Start date in ISO format YYYY-MM-DD (e.g. 2026-01-01). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | Yes | End date in ISO format YYYY-MM-DD (e.g. 2026-01-15). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `series_codes` | array<string> | Yes | One to ten BoE IADB series codes (e.g. IUDBEDR, XUDLUSS). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date_from": "2026-01-01",
  "date_to": "2026-01-10",
  "observation_count": 6,
  "observations": [
    {
      "date": "2026-01-02",
      "values": {
        "IUDBEDR": 3.75,
        "XUDLUSS": 1.3497
      }
    }
  ],
  "series_codes": [
    "IUDBEDR"
  ],
  "source_url": "https://www.bankofengland.co.uk/boeapps/database/_iadb-fromshowcolumns.asp?csv.x=yes&Datefrom=01%2FJan%2F2026&Dateto=10%2FJan%2F2026&SeriesCodes=IUDBEDR%2CXU..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date_from` | Start date of the requested range in YYYY-MM-DD format. |
| `date_to` | End date of the requested range in YYYY-MM-DD format. |
| `observation_count` | Total number of observation dates returned in the response. |
| `observations[].date` | Date of the recorded observation in YYYY-MM-DD format. |
| `observations[].values` | Object mapping each requested series code to its numeric observation value for the date. |
| `series_codes[]` | Bank of England series identifier code included in the query. |
| `source_url` | Direct URL to download or view the data export on the Bank of England database website. |

### Notes

- Dates must be formatted in ISO format YYYY-MM-DD.
- The `series_codes` parameter accepts between 1 and 10 series codes per request.
- Weekend days and bank holidays with no published values are excluded from the `observations` list.
- To retrieve policy rate changes directly without managing IADB codes, use [bankofengland-co-uk/get-bank-rate](get-bank-rate.md).
- Data comes from Bank of England Statistical Database API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bankofengland-co-uk/get-series.json`](../../../catalog/models/bankofengland-co-uk/get-series.json) · Store page: https://www.sandbase.ai/model/bankofengland-co-uk/get-series
