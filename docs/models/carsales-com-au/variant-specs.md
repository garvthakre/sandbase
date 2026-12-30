# carsales.com.au Variant Specs API: pricing, parameters and code examples

`carsales-com-au/variant-specs` · data API · carsales.com.au · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carsales-com-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsales-com-au%2Fvariant-specs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After model_overview: take `badges[].variant_id` (or the badge `url`) to read the variant's complete specs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Fvariant-specs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Fvariant-specs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsales-com-au/variant-specs", "url": "https://www.carsales.com.au/research/toyota/rav4/2027/gx/a617ccb4-fd73-4285-b39d-e6044f0b5eaa/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsales-com-au/variant-specs', {'url': 'https://www.carsales.com.au/research/toyota/rav4/2027/gx/a617ccb4-fd73-4285-b39d-e6044f0b5eaa/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsales-com-au/variant-specs", {
  "url": "https://www.carsales.com.au/research/toyota/rav4/2027/gx/a617ccb4-fd73-4285-b39d-e6044f0b5eaa/"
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
	result, err := c.Run(ctx, "carsales-com-au/variant-specs", sandbase.Params{
		"url": "https://www.carsales.com.au/research/toyota/rav4/2027/gx/a617ccb4-fd73-4285-b39d-e6044f0b5eaa/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsales-com-au/variant-specs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternative to the five identifiers: a carsales research variant URL, https://www.carsales.com.au/research/{make}/{model}/{year}/{badge}/{variant_id}/.  |
| `make` | string |  | Make.  |
| `year` | number |  | Year.  |
| `badge` | string |  | Badge slug from model_overview, e.g. `gx`.  |
| `variant_id` | string |  | Variant UUID from model_overview `badges[].variant_id`.  |
| `model_param` | string |  | Model.  |

## Details

This API returns the complete technical specification sheet and feature list for a specific vehicle variant listed on carsales.com.au. It accepts either a direct research URL or a combination of vehicle identifiers including make, model, year, badge, and variant UUID. The response includes core mechanical data, transmission and body details, indicative pricing, and itemized feature groups.

### Use cases

- Populate a detailed vehicle comparison tool with granular engine, safety, and interior specifications.
- Display standardized equipment lists and dimensions on an automotive marketplace variant page.
- Verify factory mechanical specifications like drive type, cylinders, and fuel requirements for valuation systems.
- Extract audio, safety, and comfort options to audit vehicle features against dealer inventory listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsales-com-au/variant-specs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.carsales.com.au/research/toyota/rav4/2027/gx/a617ccb4-fd73-4285-b39d-e6044f0b5eaa/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `badge` | string | No | Badge slug from model_overview, e.g. `gx`. |
| `make` | string | No | Make. |
| `model_param` | string | No | Model. |
| `url` | string | No | Alternative to the five identifiers: a carsales research variant URL, https://www.carsales.com.au/research/{make}/{model}/{year}/{badge}/{variant_id}/. |
| `variant_id` | string | No | Variant UUID from model_overview `badges[].variant_id`. |
| `year` | number | No | Year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "badge": "gx",
  "badge_name": "GX",
  "body_style": "SUV",
  "canonical_url": "https://www.carsales.com.au/research/toyota/rav4/2027/gx/",
  "country": "AU",
  "currency": "AUD",
  "cylinders": 4,
  "doors": 5,
  "drive": "2WD (Front Wheel Drive)",
  "engine": "2.5L",
  "fuel_type": "Petrol - Premium ULP",
  "gear_type": "Automatic",
  "gears": "6 speed",
  "group_count": 26,
  "groups": [
    {
      "id": "audiovisualcommunication",
      "rows": [
        {
          "label": "Inputs",
          "values": [
            "Aux input USB socket"
          ]
        }
      ],
      "tab": "Features",
      "title": "Audio, Visual & Communication"
    }
  ],
  "image_url": null,
  "make": "toyota",
  "make_name": "Toyota",
  "model": "rav4",
  "model_name": "RAV4",
  "observed_at_ms": 1798477389102,
  "price_max": null,
  "price_min": null,
  "row_count": 125,
  "title": "Toyota RAV4 2027 GX Pricing & Specifications - carsales",
  "url": "https://www.carsales.com.au/research/toyota/rav4/2027/gx/a617ccb4-fd73-4285-b39d-e6044f0b5eaa/",
  "variant_id": "a617ccb4-fd73-4285-b39d-e6044f0b5eaa",
  "variant_name": "GX Auto F",
  "year": 2027
}
```

### Response fields

| Field | Meaning |
|---|---|
| `variant_id` | The unique UUID identifying the specific vehicle variant. |
| `body_style` | The vehicle body classification, such as SUV, sedan, or hatchback. |
| `engine` | Engine displacement represented as a string, typically in liters. |
| `drive` | The drivetrain configuration, including wheel drive designation. |
| `fuel_type` | The recommended fuel category, such as Petrol - Premium ULP. |
| `gears` | The gear count and transmission speed description. |
| `groups[].title` | The display category name for a group of related features or specifications. |
| `groups[].rows[].label` | The specific feature or specification attribute name within a group. |
| `groups[].rows[].values[]` | One or more values or equipment descriptions associated with the feature label. |
| `price_min` | The lower bound of the estimated price range in AUD, which may be null if unavailable. |

### Notes

- You can supply the full research `url` as a single parameter instead of passing `make`, `model_param`, `year`, `badge`, and `variant_id` individually.
- Retrieve the required `variant_id` or badge URL from the [carsales-com-au/model-overview](model-overview.md) endpoint prior to calling this API.
- Fields such as `price_min`, `price_max`, and `image_url` can be null for upcoming model years or unpriced variants.
- Data comes from carsales.com.au and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsales-com-au/variant-specs.json`](../../../catalog/models/carsales-com-au/variant-specs.json) · Store page: https://www.sandbase.ai/model/carsales-com-au/variant-specs
