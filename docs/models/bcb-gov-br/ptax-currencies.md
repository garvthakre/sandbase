# Banco Central do Brasil open data Ptax Currencies API: pricing, parameters and code examples

`bcb-gov-br/ptax-currencies` · data API · Banco Central do Brasil open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banco-central-do-brasil-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bcb-gov-br%2Fptax-currencies#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover which currency symbols `ptax_currency` accepts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fptax-currencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bcb-gov-br%2Fptax-currencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bcb-gov-br/ptax-currencies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bcb-gov-br/ptax-currencies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bcb-gov-br/ptax-currencies", {});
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
	result, err := c.Run(ctx, "bcb-gov-br/ptax-currencies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bcb-gov-br/ptax-currencies` with the body above minus `model`.

## Details

This API lists all foreign currencies tracked by Banco Central do Brasil's PTAX exchange rate service. It returns each currency's symbol, formatted Portuguese name, and USD parity quotation type. The endpoint requires no request parameters.

### Use cases

- Retrieving valid currency symbols to pass into the [bcb-gov-br/ptax-currency](ptax-currency.md) endpoint.
- Checking whether a currency is quoted as currency per USD (type A) or USD per currency (type B).
- Displaying a localized Portuguese name for currencies quoted against the Brazilian Real.
- Populating dynamic currency selection dropdowns in foreign exchange dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bcb-gov-br/ptax-currencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "currencies": [
    {
      "nome_formatado": "Dólar australiano",
      "simbolo": "AUD",
      "tipo_moeda": "B"
    }
  ],
  "observed_at_ms": 1798474799585,
  "url": "https://olinda.bcb.gov.br/olinda/servico/PTAX/versao/v1/odata/Moedas?$format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of currencies returned in the list. |
| `currencies[]` | Array of currency objects registered in the PTAX system. |
| `currencies[].nome_formatado` | Full formatted name of the currency in Portuguese. |
| `currencies[].simbolo` | Three-letter ISO currency code, used as the currency identifier. |
| `currencies[].tipo_moeda` | Quotation type relative to the US dollar: 'A' for currency units per USD, or 'B' for USD per currency unit. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was retrieved. |
| `url` | The upstream Olinda OData endpoint URL from which the currency list was fetched. |

### Notes

- No request parameters or query filters are supported; the endpoint returns the complete currency list on every call.
- Use the value from `currencies[].simbolo` as the `moeda` query parameter when querying historical rates via [bcb-gov-br/ptax-currency](ptax-currency.md).
- To retrieve exchange rates specifically for the US dollar, use [bcb-gov-br/ptax-usd](ptax-usd.md).
- Data comes from Banco Central do Brasil open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bcb-gov-br/ptax-currencies.json`](../../../catalog/models/bcb-gov-br/ptax-currencies.json) · Store page: https://www.sandbase.ai/model/bcb-gov-br/ptax-currencies
