# Deutsche Bundesbank Statistics & Get Exchange Rates API: pricing, parameters and code examples

`bundesbank-de/get-exchange-rates` · data API · Deutsche Bundesbank Statistics & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/deutsche-bundesbank-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bundesbank-de%2Fget-exchange-rates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Getting official daily EUR reference exchange rates published by the Deutsche Bundesbank / ECB without manually constructing SDMX keys.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bundesbank-de%2Fget-exchange-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bundesbank-de%2Fget-exchange-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bundesbank-de/get-exchange-rates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bundesbank-de/get-exchange-rates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bundesbank-de/get-exchange-rates", {});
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
	result, err := c.Run(ctx, "bundesbank-de/get-exchange-rates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bundesbank-de/get-exchange-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `last_n` | number |  | Number of most recent daily observations per currency (default 1 when currency is omitted, or 5 when currency is specified).  |
| `currency` | string |  | Optional 3-letter ISO currency code (e.g. 'USD', 'GBP', 'JPY', 'CHF'). Omit to return the latest rate for all available currencies.  |

## Details

This API retrieves daily European Central Bank (ECB) euro reference exchange rates published by the Deutsche Bundesbank. It accepts an optional three-letter ISO currency code to target a single currency and a count parameter to specify how many recent observations to return. When called without parameters, it returns the latest available exchange rate snapshot across all tracked currencies.

### Use cases

- Converting foreign currency transactions into euros using official central bank reference rates.
- Retrieving recent historical daily exchange rates for a specific currency pair like EUR/USD.
- Populating daily financial accounting records with verified ECB foreign exchange figures.
- Updating multi-currency pricing dashboards with the latest daily exchange rate snapshot.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bundesbank-de/get-exchange-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | Optional 3-letter ISO currency code (e.g. 'USD', 'GBP', 'JPY', 'CHF'). Omit to return the latest rate for all available currencies. |
| `last_n` | number | No | Number of most recent daily observations per currency (default 1 when currency is omitted, or 5 when currency is specified). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "base_currency": "EUR",
  "count": 40,
  "rates": [
    {
      "currency": "AUD",
      "period": "2026-12-28",
      "rate": 1.6424,
      "series_id": "BBEX3.D.AUD.EUR.BB.AC.000"
    }
  ],
  "url": "https://api.statistiken.bundesbank.de/rest/data/BBEX3/D..EUR.BB.AC.000?format=sdmx_json&lastNObservations=1"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `base_currency` | The three-letter ISO code for the base currency, which is always 'EUR'. |
| `count` | The total number of exchange rate entries returned in the response. |
| `rates` | A list of exchange rate observations matching the query criteria. |
| `rates[].currency` | The three-letter ISO currency code of the target quote currency. |
| `rates[].period` | The observation date for the exchange rate, formatted as YYYY-MM-DD. |
| `rates[].rate` | The reference exchange rate expressing the value of 1 EUR in units of the target currency. |
| `rates[].series_id` | The unique SDMX series identifier assigned to the currency pair by the Bundesbank. |
| `url` | The underlying SDMX REST endpoint URL queried to generate the response data. |

### Notes

- The `currency` parameter requires an uppercase 3-letter ISO code such as 'USD' or 'JPY'; omitting it retrieves all currencies.
- The `last_n` parameter defaults to 1 when `currency` is omitted and defaults to 5 when a specific currency is requested.
- For custom SDMX keys and non-exchange-rate economic data, use [bundesbank-de/get-series](get-series.md).
- Data comes from Deutsche Bundesbank Statistics & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bundesbank-de/get-exchange-rates.json`](../../../catalog/models/bundesbank-de/get-exchange-rates.json) · Store page: https://www.sandbase.ai/model/bundesbank-de/get-exchange-rates
