# ECB FX Rates API: pricing, parameters and code examples

`ecb/fx-rates` · data API · European Central Bank · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-central-bank.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ecb%2Ffx-rates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get official European Central Bank reference exchange rates and derived cross rates by currency codes, single dates, or historical date ranges.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ecb%2Ffx-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ecb%2Ffx-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ecb/fx-rates", "currencies": ["USD", "JPY"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ecb/fx-rates', {'currencies': ['USD', 'JPY']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ecb/fx-rates", {
  "currencies": [
    "USD",
    "JPY"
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
	result, err := c.Run(ctx, "ecb/fx-rates", sandbase.Params{
		"currencies": []any{"USD", "JPY"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ecb/fx-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `base` | string |  | With quote: also derive the cross rate quote-per-base (e.g. base USD, quote JPY gives JPY per 1 USD) from the two EUR legs on each common date. Non-EUR. Pattern: ^[A-Za-z]{3}$.  |
| `date` | string |  | One day, YYYY-MM-DD. Weekends and TARGET holidays have no rates (not_found). Mutually exclusive with start_date/end_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `quote` | string |  | With base: the currency the cross rate is expressed in. Non-EUR, different from base. Pattern: ^[A-Za-z]{3}$.  |
| `end_date` | string |  | Last day of a range, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `currencies` | array |  | ISO 4217 codes of the currencies to quote against the euro, e.g. ["USD", "JPY", "GBP"]. Case-insensitive. EUR itself is not a series (every rate is per 1 EUR). Optional when base/quote is given.  |
| `start_date` | string |  | First day of a range, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns official European Central Bank (ECB) foreign exchange reference rates, expressed as units of currency per 1 EUR. It accepts target currency codes to retrieve figures for the latest available business day, a specific calendar date, or a date range. It can also calculate cross rates between two non-euro currencies using the EUR legs from the same date.

### Use cases

- Retrieve the latest EUR/USD and EUR/JPY reference rates for end-of-day balance sheet valuation.
- Look up official EUR exchange rates on a specific historical date for customs or tax reporting.
- Pull a multi-week historical series of EUR/GBP rates for financial modeling.
- Compute derived non-euro currency pairs, such as USD/JPY, from common-date ECB reference data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ecb/fx-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"currencies": ["USD", "JPY"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `base` | string | No | With quote: also derive the cross rate quote-per-base (e.g. base USD, quote JPY gives JPY per 1 USD) from the two EUR legs on each common date. Non-EUR. Pattern: ^[A-Za-z]{3}$. |
| `currencies` | array<string> | No | ISO 4217 codes of the currencies to quote against the euro, e.g. ["USD", "JPY", "GBP"]. Case-insensitive. EUR itself is not a series (every rate is per 1 EUR). Optional when base/quote is given. |
| `date` | string | No | One day, YYYY-MM-DD. Weekends and TARGET holidays have no rates (not_found). Mutually exclusive with start_date/end_date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `end_date` | string | No | Last day of a range, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `quote` | string | No | With base: the currency the cross rate is expressed in. Non-EUR, different from base. Pattern: ^[A-Za-z]{3}$. |
| `start_date` | string | No | First day of a range, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: European Central Bank (ECB Data Portal)",
  "cross_rates": [],
  "end_date": null,
  "missing_currencies": [],
  "mode": "latest",
  "modifications": null,
  "observed_at_ms": 1797263087623,
  "publication_note": "ECB euro foreign exchange reference rates are units of currency per 1 EUR, set at the 14:15 CET concertation and published around 16:00 CET on TARGET busines...",
  "rates": [
    {
      "currency": "USD",
      "currency_name": "US dollar",
      "date": "2026-12-14",
      "obs_status": "A",
      "rate": 1.0754,
      "series_key": "D.USD.EUR.SP00.A"
    }
  ],
  "source_url": "https://data-api.ecb.europa.eu/service/data/EXR/D.USD+JPY.EUR.SP00.A?format=jsondata&lastNObservations=1",
  "start_date": null,
  "terms_url": "https://www.ecb.europa.eu/services/disclaimer/html/index.en.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `rates[].currency` | Three-letter ISO 4217 code of the currency quoted against the euro. |
| `rates[].currency_name` | Full name of the quoted currency. |
| `rates[].date` | Observation date for the exchange rate in YYYY-MM-DD format. |
| `rates[].rate` | Exchange rate value expressed as units of the currency per 1 EUR. |
| `rates[].obs_status` | ECB observation status code, such as 'A' for standard observations. |
| `rates[].series_key` | ECB time series identifier matching the EXR dataflow convention. |
| `mode` | Mode applied to the request, such as 'latest' or a date-bound query. |
| `cross_rates` | Array containing computed exchange rates between non-EUR base and quote parameters. |
| `observed_at_ms` | Epoch timestamp in milliseconds recorded when the request was evaluated. |

### Notes

- Date parameters require `YYYY-MM-DD` formatting, and the `date` parameter cannot be combined with `start_date` or `end_date`.
- Rates are only published around 16:00 CET on TARGET business days; weekends and TARGET bank holidays return no observation data.
- For direct access to arbitrary ECB datasets outside foreign exchange, see [ecb/series](series.md) and [ecb/search-dataflows](search-dataflows.md).
- Data comes from ECB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ecb/fx-rates.json`](../../../catalog/models/ecb/fx-rates.json) · Store page: https://www.sandbase.ai/model/ecb/fx-rates
