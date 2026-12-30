# Frankfurter ECB Exchange Rates Currencies API: pricing, parameters and code examples

`frankfurter/currencies` · data API · Frankfurter ECB Exchange Rates · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/frankfurter-ecb-exchange-rates.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=frankfurter%2Fcurrencies#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to discover valid 3-letter currency codes before querying latest_rates or historical_rates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=frankfurter%2Fcurrencies#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=frankfurter%2Fcurrencies#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "frankfurter/currencies"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('frankfurter/currencies', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("frankfurter/currencies", {});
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
	result, err := c.Run(ctx, "frankfurter/currencies", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/frankfurter/currencies` with the body above minus `model`.

## Details

This API returns a complete list of supported currencies, providing the three-letter ISO 4217 code and full name for each currency. It requires no request parameters, path variables, or body payload. Use this endpoint to discover all valid currency identifiers before querying exchange rate data.

### Use cases

- Populate currency selection dropdowns in multi-currency checkout and billing interfaces.
- Validate user-entered currency symbols before processing transactions or storing records.
- Look up and display full currency names alongside three-letter ISO codes in financial reports.
- Retrieve valid base and quote currency parameters prior to requesting exchange rates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/frankfurter/currencies" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "currencies": [
    {
      "code": "AUD",
      "name": "Australian Dollar"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `currencies` | Array containing the complete collection of supported currency objects. |
| `currencies[]` | Object containing the code and full name for an individual currency. |
| `currencies[].code` | Three-letter ISO 4217 currency identifier represented as an uppercase string, such as AUD. |
| `currencies[].name` | Full English display name of the currency represented as a string, such as Australian Dollar. |

### Notes

- The endpoint accepts an empty request body and requires no query parameters to retrieve the currency list.
- Responses are unpaginated and return all supported currency objects in a single array without pagination tokens or total count metadata.
- Use the returned currency codes as valid inputs when requesting [frankfurter/latest-rates](latest-rates.md) or [frankfurter/historical-rates](historical-rates.md).
- Data comes from Frankfurter ECB Exchange Rates and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/frankfurter/currencies.json`](../../../catalog/models/frankfurter/currencies.json) · Store page: https://www.sandbase.ai/model/frankfurter/currencies
