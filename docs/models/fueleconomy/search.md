# fueleconomy.gov vehicle fuel economy Search API: pricing, parameters and code examples

`fueleconomy/search` · data API · fueleconomy.gov vehicle fuel economy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fueleconomy-gov-vehicle-fuel-economy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fueleconomy%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding a vehicle id for records_get, or enumerating the years/makes/models the dataset covers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fueleconomy%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fueleconomy%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fueleconomy/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fueleconomy/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fueleconomy/search", {});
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
	result, err := c.Run(ctx, "fueleconomy/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fueleconomy/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string |  | Make exactly as the makes menu lists it (needs year).  |
| `year` | number |  | Model year (1984 to the current preliminary year).  |
| `model_param` | string |  | Model exactly as the models menu lists it (needs year and make).  |

## Details

The site's menu drill-down from the REST service: model years (no input), makes for a year, models for a year and make, or trims with vehicle ids for a year, make and model. Make and model must match the menu values exactly (e.g. `Civic 4Dr`); a non-matching combination is not_found.

### When to use

Finding a vehicle id for records_get, or enumerating the years/makes/models the dataset covers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fueleconomy/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | No | Make exactly as the makes menu lists it (needs year). |
| `model_param` | string | No | Model exactly as the models menu lists it (needs year and make). |
| `year` | number | No | Model year (1984 to the current preliminary year). |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4,
  "items": [
    {
      "text": "Auto (AV-S7), 4 cyl, 2.0 L, SIDI",
      "value": "49288"
    }
  ],
  "level": "options",
  "make": "Honda",
  "model": "Civic 4Dr",
  "observed_at_ms": 1792358498270,
  "retrieved_at": "2026-10-18T21:21:38Z",
  "source_url": "https://www.fueleconomy.gov/ws/rest/vehicle/menu/options?year=2026&make=Honda&model=Civic%204Dr",
  "value_meaning": "vehicle id (records_get.id)",
  "year": 2026
}
```

### Notes

- Data comes from fueleconomy.gov vehicle fuel economy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fueleconomy/search.json`](../../../catalog/models/fueleconomy/search.json) · Store page: https://www.sandbase.ai/model/fueleconomy/search
