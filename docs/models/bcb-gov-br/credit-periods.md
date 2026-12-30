# Banco Central do Brasil open data Credit Periods API: pricing, parameters and code examples

`bcb-gov-br/credit-periods` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fcredit-periods#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List five-business-day credit rate observation periods from Banco Central do Brasil. Filter records by date prefix and paginate using skip and top.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fcredit-periods#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fcredit-periods#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/credit-periods"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/credit-periods', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/credit-periods", {});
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
	result, err := c.Run(ctx, "bcb-gov-br/credit-periods", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/credit-periods` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `top` | number |  | Top.  |
| `skip` | number |  | Skip.  |
| `prefix` | string |  | YYYY or YYYY-MM: only periods starting in that year or month. Pattern: ^[0-9]{4}(-[0-9]{2})?$.  |

## Details

This API returns published five-business-day observation periods for daily credit-rate rankings, ordered newest first. It accepts an optional year or year-month prefix filter alongside standard pagination parameters. The returned period start dates serve as input keys for querying detailed daily credit rates.

### Use cases

- Identifying the latest available five-day credit reporting window before retrieving rate tables.
- Listing all published reporting periods for a specific year or month using date prefixes.
- Paginating through historical five-business-day credit periods dating back to January 2012.
- Validating whether a specific start date exists before requesting detailed daily credit rankings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/credit-periods" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `prefix` | string | No | YYYY or YYYY-MM: only periods starting in that year or month. Pattern: ^[0-9]{4}(-[0-9]{2})?$. |
| `skip` | number | No | Skip. |
| `top` | number | No | Top. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 50,
  "next_skip": 50,
  "observed_at_ms": 1798474795985,
  "periods": [
    {
      "fim_periodo": "2026-12-11",
      "inicio_periodo": "2026-12-07"
    }
  ],
  "prefix": null,
  "skip": 0,
  "top": 50,
  "url": "https://olinda.bcb.gov.br/olinda/servico/taxaJuros/versao/v1/odata/PeriodosDisponiveis?$orderby=inicioPeriodo%20desc&$top=50&$skip=0&$format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of period records returned in the current response page. |
| `next_skip` | The offset value to supply in the skip parameter to fetch the next page of results. |
| `observed_at_ms` | Unix timestamp in milliseconds when the response was generated. |
| `periods[]` | A list of five-business-day credit reporting periods sorted in descending order. |
| `periods[].inicio_periodo` | Start date of the reporting period formatted as YYYY-MM-DD. |
| `periods[].fim_periodo` | End date of the reporting period formatted as YYYY-MM-DD. |
| `prefix` | The date filter applied to inicio_periodo, matching either YYYY or YYYY-MM, or null if no filter was set. |
| `skip` | The number of records skipped for pagination in the current request. |
| `top` | The maximum number of records requested for the current page. |
| `url` | The underlying query URL executed for the request. |

### Notes

- Each returned `inicio_periodo` value can be used directly as the period parameter in [credit_rates_daily](credit-rates-daily.md).
- Filter periods by setting `prefix` to `YYYY` or `YYYY-MM`; invalid patterns will result in an error.
- Historical coverage begins on 2012-01-02, with the newest period typically lagging current time by about 14 business days.
- The API does not return a total record count; continue paginating with `skip` and `top` until the `periods` list returns fewer items than requested.
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/credit-periods.json`](../../../catalog/models/bcb-gov-br/credit-periods.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/credit-periods
