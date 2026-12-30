# Banca d'Italia Exchange Rate History API: pricing, parameters and code examples

`bancaditalia-it/exchange-rate-history` · data API · Banca d'Italia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banca-d-italia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bancaditalia-it%2Fexchange-rate-history#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To retrieve historical daily EUR or USD exchange rates for a specific currency over a date range.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bancaditalia-it%2Fexchange-rate-history#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bancaditalia-it%2Fexchange-rate-history#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bancaditalia-it/exchange-rate-history", "currency": "USD", "end_date": "2026-11-06", "start_date": "2026-11-02"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bancaditalia-it/exchange-rate-history', {'currency': 'USD', 'end_date': '2026-11-06', 'start_date': '2026-11-02'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bancaditalia-it/exchange-rate-history", {
  "currency": "USD",
  "end_date": "2026-11-06",
  "start_date": "2026-11-02"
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
	result, err := c.Run(ctx, "bancaditalia-it/exchange-rate-history", sandbase.Params{
		"currency": "USD",
		"end_date": "2026-11-06",
		"start_date": "2026-11-02",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bancaditalia-it/exchange-rate-history` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Response language: 'en' (default) or 'it'.  |
| `currency` | string | yes | 3-letter ISO 4217 target currency code (e.g. 'USD', 'GBP', 'JPY', 'CHF'). Pattern: ^[A-Za-z]{3}$.  |
| `end_date` | string | yes | End date inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `start_date` | string | yes | Start date inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `base_currency` | string |  | Reference base currency: 'EUR' (default) or 'USD'.  |

## Details

This API returns historical daily foreign exchange rate series for a specified target currency against EUR or USD over a defined time window. Requests require a 3-letter ISO 4217 currency code along with inclusive start and end dates formatted as YYYY-MM-DD. You can optionally set the base currency to EUR or USD and choose English or Italian for descriptive text.

### Use cases

- Auditing cross-border transactions using official central bank daily reference fixings.
- Plotting daily currency trend charts over custom date intervals for financial reporting.
- Reconciling multi-currency general ledgers against historical European exchange rates.
- Backtesting automated trading and treasury hedging models on historical exchange rate time series.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bancaditalia-it/exchange-rate-history" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"currency": "USD", "end_date": "2026-11-06", "start_date": "2026-11-02"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `base_currency` | string | No | Reference base currency: 'EUR' (default) or 'USD'. |
| `currency` | string | Yes | 3-letter ISO 4217 target currency code (e.g. 'USD', 'GBP', 'JPY', 'CHF'). Pattern: ^[A-Za-z]{3}$. |
| `end_date` | string | Yes | End date inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `lang` | string | No | Response language: 'en' (default) or 'it'. |
| `start_date` | string | Yes | Start date inclusive (YYYY-MM-DD). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "base_currency": "EUR",
  "count": 5,
  "currency_iso": "USD",
  "currency_name": "U.S. Dollar",
  "end_date": "2026-11-06",
  "exchange_convention_code": "C",
  "lang": "en",
  "rates": [
    {
      "avg_rate": 1.1216,
      "exchange_convention": "Foreign currency amount for 1 Euro.",
      "reference_date": "2026-11-02"
    }
  ],
  "start_date": "2026-11-02",
  "timezone_reference": "Dates refer to the Central European Time Zone",
  "uic_code": "001"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `base_currency` | The reference base currency code for the quotation, either EUR or USD. |
| `currency_iso` | The 3-letter ISO 4217 code of the target currency. |
| `currency_name` | The full name of the target currency in the requested response language. |
| `count` | The total number of daily rate entries returned in the rates array. |
| `rates[].reference_date` | The fixing date for the currency rate in YYYY-MM-DD format. |
| `rates[].avg_rate` | The official daily average exchange rate for the reference date. |
| `rates[].exchange_convention` | The quotation rule explaining how the rate maps between base and target currencies. |
| `timezone_reference` | The time zone applied to the reference dates, typically Central European Time. |
| `uic_code` | The numeric currency identifier assigned by the Italian Foreign Exchange Office (Ufficio Italiano dei Cambi). |

### Notes

- Start and end dates must be formatted as YYYY-MM-DD and represent inclusive boundaries.
- The rates list returns empty when the selected date range contains only weekends, public holidays, or days without official fixings.
- To look up available currency codes, call [bancaditalia-it/list-currencies](list-currencies.md), or retrieve current day figures using [bancaditalia-it/latest-exchange-rates](latest-exchange-rates.md).
- Data comes from Banca d'Italia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bancaditalia-it/exchange-rate-history.json`](../../../catalog/models/bancaditalia-it/exchange-rate-history.json) · Store page: https://www.sandbase.ai/model/bancaditalia-it/exchange-rate-history
