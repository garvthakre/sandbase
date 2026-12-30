# Banca d'Italia Latest Exchange Rates API: pricing, parameters and code examples

`bancaditalia-it/latest-exchange-rates` · data API · Banca d'Italia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banca-d-italia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bancaditalia-it%2Flatest-exchange-rates#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To retrieve current official Euro/USD exchange rates published by the Bank of Italy for all 172 tracked currencies or a specific currency.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bancaditalia-it%2Flatest-exchange-rates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bancaditalia-it%2Flatest-exchange-rates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bancaditalia-it/latest-exchange-rates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bancaditalia-it/latest-exchange-rates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bancaditalia-it/latest-exchange-rates", {});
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
	result, err := c.Run(ctx, "bancaditalia-it/latest-exchange-rates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bancaditalia-it/latest-exchange-rates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Response language for currency and country names: 'en' (default) or 'it'.  |
| `currency` | string |  | Optional 3-letter ISO 4217 currency code filter (e.g. 'USD', 'GBP', 'JPY'). Omit to return all currencies. Pattern: ^[A-Za-z]{3}$.  |

## Details

This API retrieves the latest official foreign exchange reference rates published by the Bank of Italy against EUR and USD for up to 172 currencies. It accepts an optional 3-letter ISO currency code to filter the output and an optional language parameter for localized names.

### Use cases

- Convert daily multi-currency transactions against official European Central Bank and Bank of Italy reference values.
- Look up current official EUR and USD conversion rates for a specific ISO currency code.
- Populate accounting systems with daily exchange benchmarks for tax and auditing compliance.
- Display localized currency and country labels in English or Italian for financial dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bancaditalia-it/latest-exchange-rates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `currency` | string | No | Optional 3-letter ISO 4217 currency code filter (e.g. 'USD', 'GBP', 'JPY'). Omit to return all currencies. Pattern: ^[A-Za-z]{3}$. |
| `lang` | string | No | Response language for currency and country names: 'en' (default) or 'it'. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 172,
  "lang": "en",
  "rates": [
    {
      "country": "AFGHANISTAN (Islamic State of)",
      "currency": "Afghani",
      "eur_rate": 71.8808,
      "iso_code": "AFN",
      "reference_date": "2026-12-28",
      "uic_code": "115",
      "usd_exchange_convention": "Foreign currency amount for 1 Dollar.",
      "usd_exchange_convention_code": "C",
      "usd_rate": 67.323
    }
  ],
  "reference_date": "2026-12-28",
  "timezone_reference": "Dates refer to the Central European Time Zone",
  "total_records": 172
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of currency rate records returned in the current response. |
| `lang` | The language code used for country and currency names, such as 'en' or 'it'. |
| `reference_date` | The publication date for the exchange rate dataset formatted as YYYY-MM-DD. |
| `rates[].iso_code` | The 3-letter ISO 4217 standard currency code (e.g., AFN, ALL). |
| `rates[].eur_rate` | The official reference exchange rate expressed relative to 1 Euro. |
| `rates[].usd_rate` | The official reference exchange rate expressed relative to 1 US Dollar. |
| `rates[].usd_exchange_convention` | A text description clarifying the quotation convention used for the US Dollar rate calculation. |
| `rates[].uic_code` | The unique numeric currency identifier code assigned by the Italian Foreign Exchange Office (Ufficio Italiano dei Cambi). |

### Notes

- The `currency` parameter expects a 3-letter ISO 4217 code (e.g., 'USD', 'GBP'); invalid or unavailable codes result in a `not_found` response.
- Dates are aligned to the Central European Time Zone (CET/CEST).
- To retrieve earlier conversion data or find supported currency codes, use [bancaditalia-it/exchange-rate-history](exchange-rate-history.md) or [bancaditalia-it/list-currencies](list-currencies.md).
- Data comes from Banca d'Italia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bancaditalia-it/latest-exchange-rates.json`](../../../catalog/models/bancaditalia-it/latest-exchange-rates.json) · Store page: https://www.sandbase.ai/model/bancaditalia-it/latest-exchange-rates
