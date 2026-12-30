# Bank of England Statistical Database API Get Bank Rate API: pricing, parameters and code examples

`bankofengland-co-uk/get-bank-rate` · data API · Bank of England Statistical Database API · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bank-of-england-statistical-database-api.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bankofengland-co-uk%2Fget-bank-rate#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Looking up the UK central bank base interest rate over a historical or recent date window.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bankofengland-co-uk%2Fget-bank-rate#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bankofengland-co-uk%2Fget-bank-rate#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bankofengland-co-uk/get-bank-rate", "date_from": "2026-01-01", "date_to": "2026-01-15"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bankofengland-co-uk/get-bank-rate', {'date_from': '2026-01-01', 'date_to': '2026-01-15'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bankofengland-co-uk/get-bank-rate", {
  "date_from": "2026-01-01",
  "date_to": "2026-01-15"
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
	result, err := c.Run(ctx, "bankofengland-co-uk/get-bank-rate", sandbase.Params{
		"date_from": "2026-01-01",
		"date_to": "2026-01-15",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bankofengland-co-uk/get-bank-rate` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date_to` | string | yes | End date in ISO format YYYY-MM-DD (e.g. 2026-01-15). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `date_from` | string | yes | Start date in ISO format YYYY-MM-DD (e.g. 2026-01-01). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API retrieves historical and current daily observations of the Bank of England Official Bank Rate (series IUDBEDR). It requires a date range specified by a start date and an end date. The response includes an array of daily interest rate percentages along with metadata about the query.

### Use cases

- Backtesting financial models and algorithmic trading strategies against historical UK base rate changes.
- Auditing variable-rate lending portfolios and commercial contracts against official interest rate benchmarks.
- Tracking recent Monetary Policy Committee policy adjustments across a specific billing window.
- Displaying UK central bank interest rate time series in macroeconomic reporting dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bankofengland-co-uk/get-bank-rate" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"date_from": "2026-01-01", "date_to": "2026-01-15"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `date_from` | string | Yes | Start date in ISO format YYYY-MM-DD (e.g. 2026-01-01). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | Yes | End date in ISO format YYYY-MM-DD (e.g. 2026-01-15). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date_from": "2026-01-01",
  "date_to": "2026-01-15",
  "observation_count": 10,
  "observations": [
    {
      "date": "2026-01-02",
      "rate": 3.75
    }
  ],
  "series_code": "IUDBEDR",
  "source_url": "https://www.bankofengland.co.uk/boeapps/database/_iadb-fromshowcolumns.asp?csv.x=yes&Datefrom=01%2FJan%2F2026&Dateto=15%2FJan%2F2026&SeriesCodes=IUDBEDR&CSVF..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `date_from` | The query start date in YYYY-MM-DD format. |
| `date_to` | The query end date in YYYY-MM-DD format. |
| `observation_count` | The total number of daily observations returned in the date window. |
| `observations[]` | List of daily interest rate records within the requested date range. |
| `observations[].date` | The date of the observation in YYYY-MM-DD format. |
| `observations[].rate` | The official Bank Rate expressed as a percentage. |
| `series_code` | The Bank of England series code identifier, which is IUDBEDR for the Bank Rate. |
| `source_url` | The direct URL to the Bank of England statistical database query generating the dataset. |

### Notes

- Both date_from and date_to parameters must follow the strict ISO 8601 YYYY-MM-DD format.
- Observations reflect business days and exclude weekends and UK bank holidays when official rates are not reported.
- To look up other economic indicators and data series from the Bank of England, use [bankofengland-co-uk/get-series](get-series.md).
- Data comes from Bank of England Statistical Database API and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bankofengland-co-uk/get-bank-rate.json`](../../../catalog/models/bankofengland-co-uk/get-bank-rate.json) · Store page: https://www.sandbase.ai/model/bankofengland-co-uk/get-bank-rate
