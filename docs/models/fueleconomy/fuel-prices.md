# fueleconomy.gov vehicle fuel economy Fuel Prices API: pricing, parameters and code examples

`fueleconomy/fuel-prices` · data API · fueleconomy.gov vehicle fuel economy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fueleconomy-gov-vehicle-fuel-economy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fueleconomy%2Ffuel-prices#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Context for fuelCost08 / fuelCostA08 on vehicle records.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fueleconomy%2Ffuel-prices#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fueleconomy%2Ffuel-prices#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fueleconomy/fuel-prices"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fueleconomy/fuel-prices', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fueleconomy/fuel-prices", {});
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
	result, err := c.Run(ctx, "fueleconomy/fuel-prices", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fueleconomy/fuel-prices` with the body above minus `model`.

## Details

The current fuel prices fueleconomy.gov uses for its annual fuel cost figures (USD per gallon; electricity per kWh).

### When to use

Context for fuelCost08 / fuelCostA08 on vehicle records.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fueleconomy/fuel-prices" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cng": 3.08,
  "currency": "USD",
  "diesel": 6.18,
  "e85": 3.31,
  "electric": 0.15,
  "extra": {},
  "lpg": 3.59,
  "midgrade": 4.96,
  "observed_at_ms": 1792358508037,
  "premium": 5.37,
  "regular": 4.33,
  "retrieved_at": "2026-10-18T21:21:47Z",
  "source_url": "https://www.fueleconomy.gov/ws/rest/fuelprices",
  "unit": "per gallon (electric: per kWh)"
}
```

### Notes

- Data comes from fueleconomy.gov vehicle fuel economy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fueleconomy/fuel-prices.json`](../../../catalog/models/fueleconomy/fuel-prices.json) · Store page: https://www.sandbase.ai/model/fueleconomy/fuel-prices
