# Nager.Date Public Holidays Available Countries API: pricing, parameters and code examples

`nager-at/available-countries` · data API · Nager.Date Public Holidays · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nager-date-public-holidays.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=nager-at%2Favailable-countries#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to check whether a country is supported and obtain its 2-letter ISO code.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=nager-at%2Favailable-countries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=nager-at%2Favailable-countries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "nager-at/available-countries"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('nager-at/available-countries', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("nager-at/available-countries", {});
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
	result, err := c.Run(ctx, "nager-at/available-countries", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/nager-at/available-countries` with the body above minus `model`.

## Details

This API returns a list of all countries currently supported by the public holiday service. It requires no request parameters or request body. Each record in the response includes the country's common English name and its two-letter ISO code.

### Use cases

- Check whether a specific country is supported before querying holiday data.
- Populate country selection dropdowns in international scheduling and payroll tools.
- Map full country names to their ISO 3166-1 alpha-2 codes for downstream holiday requests.
- Validate user-supplied country codes against the list of available holiday regions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/nager-at/available-countries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "countries": [
    {
      "country_code": "AD",
      "name": "Andorra"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `countries` | List containing all supported country records. |
| `countries[]` | Individual country object containing identifying information. |
| `countries[].country_code` | Two-letter ISO 3166-1 alpha-2 country code. |
| `countries[].name` | Full common name of the country in English. |

### Notes

- The endpoint takes no query parameters or request body and returns the entire list in a single payload.
- There is no pagination; all supported countries are returned in the initial response.
- Use the values from `country_code` as inputs for endpoints such as [nager-at/public-holidays](public-holidays.md) and [nager-at/country-info](country-info.md).
- Data comes from Nager.Date Public Holidays and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/nager-at/available-countries.json`](../../../catalog/models/nager-at/available-countries.json) · Store page: https://www.sandbase.ai/model/nager-at/available-countries
