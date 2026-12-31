# carsales.com.au Vehicle Models API: pricing, parameters and code examples

`carsales-com-au/list-models` · data API · carsales.com.au · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carsales-com-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsales-com-au%2Flist-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After list_makes, to pick the `model` slug for model_overview, owner_reviews or variant_specs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Flist-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Flist-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsales-com-au/list-models", "make": "toyota"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsales-com-au/list-models', {'make': 'toyota'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsales-com-au/list-models", {
  "make": "toyota"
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
	result, err := c.Run(ctx, "carsales-com-au/list-models", sandbase.Params{
		"make": "toyota",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsales-com-au/list-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make slug from list_makes, e.g. `toyota`.  |

## Details

This API returns the current new-car showroom models available for a specified automotive make in Australia. It accepts a single make slug and provides model names, slugs, body styles, fuel types, showroom URLs, and estimated drive-away price ranges in AUD.

### Use cases

- Populate model selection dropdowns filtered by vehicle make.
- Retrieve the model slug required for detailed lookups in downstream endpoints.
- Display starting and maximum drive-away price ranges across a brand's current vehicle lineup.
- Filter available new vehicles by body style, fuel configuration, or lifestyle tags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsales-com-au/list-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "toyota"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make slug from list_makes, e.g. `toyota`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 15,
  "country": "AU",
  "make": "toyota",
  "make_name": "Toyota",
  "models": [
    {
      "body_style": "Sedan",
      "fuel_type": "Hybrid",
      "image_url": "https://carsales.pxcrush.net/car/spec/S000FDHD.jpg",
      "lifestyles": [
        "Family"
      ],
      "marketplace_url": "https://www.carsales.com.au/cars/new/toyota/camry/",
      "model": "Camry",
      "name": "Toyota Camry",
      "price_label": "Indicative drive away price",
      "price_max": 60569,
      "price_min": 43624,
      "price_text": "$43,624 - $60,569",
      "slug": "camry",
      "url": "https://www.carsales.com.au/research/toyota/camry/"
    }
  ],
  "observed_at_ms": 1798474359036,
  "url": "https://www.carsales.com.au/research/toyota/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of models returned for the specified make. |
| `make` | The normalized identifier slug for the vehicle manufacturer. |
| `models[].slug` | URL-safe identifier for the model, used as a key in subsequent API requests. |
| `models[].name` | Full display name of the model including the make prefix. |
| `models[].body_style` | Vehicle body classification, such as Sedan or SUV. |
| `models[].fuel_type` | Engine fuel configuration, represented as single or comma-separated powertrain types. |
| `models[].lifestyles[]` | Target lifestyle or category tags associated with the model, such as Family or Green. |
| `models[].price_min` | Lowest estimated drive-away price for the model in Australian dollars (AUD). |
| `models[].price_max` | Highest estimated drive-away price for the model in Australian dollars (AUD). |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the data was recorded. |

### Notes

- Obtain valid input slugs using [carsales-com-au/list-makes](list-makes.md) before querying this endpoint.
- Pass the returned `models[].slug` values into [carsales-com-au/model-overview](model-overview.md) or [carsales-com-au/variant-specs](variant-specs.md) for deeper vehicle specifications.
- Prices are reported in whole Australian dollars (AUD) and represent estimated drive-away figures rather than final transaction costs.
- The response does not use pagination; all current models for the selected make are returned in the `models` array.
- Data comes from carsales.com.au and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsales-com-au/list-models.json`](../../../catalog/models/carsales-com-au/list-models.json) · Store page: https://www.sandbase.ai/model/carsales-com-au/list-models
