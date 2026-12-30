# SUNAT Peru Tax & Customs Get Daily Exchange Rate API: pricing, parameters and code examples

`sunat-gob-pe/get-daily-exchange-rate` · data API · SUNAT Peru Tax & Customs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/sunat-peru-tax-customs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=sunat-gob-pe%2Fget-daily-exchange-rate#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Getting today's official Peruvian tax exchange rate (Tipo de Cambio SUNAT) for accounting, invoicing, or customs valuation.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=sunat-gob-pe%2Fget-daily-exchange-rate#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=sunat-gob-pe%2Fget-daily-exchange-rate#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "sunat-gob-pe/get-daily-exchange-rate"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('sunat-gob-pe/get-daily-exchange-rate', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("sunat-gob-pe/get-daily-exchange-rate", {});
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
	result, err := c.Run(ctx, "sunat-gob-pe/get-daily-exchange-rate", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/sunat-gob-pe/get-daily-exchange-rate` with the body above minus `model`.

## Details

This API returns the latest official daily USD to PEN exchange rate published by Peru's tax and customs authority (SUNAT). It provides both buy and sell rates alongside the effective publication date. The endpoint requires no input parameters.

### Use cases

- Calculating PEN tax and invoice amounts for transactions billed in USD.
- Determining customs valuation and duties for imported merchandise entering Peru.
- Updating daily exchange rate tables automatically in ERP and accounting systems.
- Verifying currency conversions used in periodic Peruvian tax declarations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/sunat-gob-pe/get-daily-exchange-rate" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "buy": 3.485,
  "currency": "USD/PEN",
  "date": "28/12/2026",
  "sell": 3.498,
  "url": "https://www.sunat.gob.pe/a/txt/tipoCambio.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `buy` | The official SUNAT buy exchange rate for USD in Peruvian Soles (PEN), formatted as a decimal number. |
| `currency` | The currency pair code for the rate, representing USD to PEN. |
| `date` | The effective date of the exchange rate, formatted as DD/MM/YYYY. |
| `sell` | The official SUNAT sell exchange rate for USD in Peruvian Soles (PEN), formatted as a decimal number. |
| `url` | The full URL of the official SUNAT text file where the daily rate is published. |

### Notes

- The endpoint takes an empty request body and always returns the single most recent daily exchange rate.
- Dates are returned in Peruvian standard day/month/year format (DD/MM/YYYY).
- To retrieve historical rates for a full billing period rather than just today's rate, use [sunat-gob-pe/list-monthly-exchange-rates](list-monthly-exchange-rates.md).
- Data comes from SUNAT Peru Tax & Customs and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/sunat-gob-pe/get-daily-exchange-rate.json`](../../../catalog/models/sunat-gob-pe/get-daily-exchange-rate.json) · Store page: https://www.sandbase.ai/model/sunat-gob-pe/get-daily-exchange-rate
