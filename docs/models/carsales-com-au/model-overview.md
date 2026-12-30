# carsales.com.au Model Overview API: pricing, parameters and code examples

`carsales-com-au/model-overview` · data API · carsales.com.au · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carsales-com-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsales-com-au%2Fmodel-overview#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

For a make/model from list_models: pricing, trims and a few live listings in one call; the `badges[].variant_id` feeds variant_specs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Fmodel-overview#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Fmodel-overview#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsales-com-au/model-overview", "make": "toyota", "model_param": "rav4"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsales-com-au/model-overview', {'make': 'toyota', 'model_param': 'rav4'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsales-com-au/model-overview", {
  "make": "toyota",
  "model_param": "rav4"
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
	result, err := c.Run(ctx, "carsales-com-au/model-overview", sandbase.Params{
		"make": "toyota",
		"model_param": "rav4",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsales-com-au/model-overview` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make slug, e.g. `toyota`.  |
| `year` | number |  | Model year page; omit for the current year the site shows by default.  |
| `model_param` | string | yes | Model slug, e.g. `rav4`, `landcruiser-prado`.  |

## Details

This API retrieves research and overview data for a specific vehicle make and model, optionally filtered by model year. It returns indicative Australian Dollar pricing, core vehicle specifications, trim levels (badges) with associated variant IDs, editorial FAQs, and a sample of live classified listings. Required inputs are the make and model URL slugs, with an optional year parameter.

### Use cases

- Displaying overview specifications, pricing brackets, and available trim levels on a vehicle research page.
- Extracting `badges[].variant_id` values to query full technical specifications in subsequent workflows.
- Previewing currently available inventory for a specific car model alongside its official catalog data.
- Listing historical model years to populate navigation menus or year-picker dropdowns for a vehicle.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsales-com-au/model-overview" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "toyota", "model_param": "rav4"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make slug, e.g. `toyota`. |
| `model_param` | string | Yes | Model slug, e.g. `rav4`, `landcruiser-prado`. |
| `year` | number | No | Model year page; omit for the current year the site shows by default. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "badges": [
    {
      "description": "SUV 2 variants",
      "image_url": "https://carsales.pxcrush.net/car/spec/S000GW36.jpg?pxc_method=GravityFill&width=480&height=320&watermark=1781393740",
      "name": "GX",
      "popular_features": [
        "Fuel Economy: 4.5L - 4.6L / 100km"
      ],
      "price_label": "Indicative drive away price",
      "price_text": "$49,744 - $55,647",
      "slug": "gx",
      "url": "https://www.carsales.com.au/research/toyota/rav4/2027/gx/a617ccb4-fd73-4285-b39d-e6044f0b5eaa/",
      "variant_id": "a617ccb4-fd73-4285-b39d-e6044f0b5eaa"
    }
  ],
  "body_style": "suv",
  "country": "AU",
  "currency": "AUD",
  "description": "Research and explore the Toyota RAV4. Delve into comprehensive reviews, feature comparisons, pricing, specs and more across the Toyota RAV4 range.",
  "faqs": [
    {
      "answer": "The Toyota RAV4 2027 has 11 variants. The length ranges from 4600 to 4645mm, the height ranges from 1680 to 1685mm and the width ranges from 1855 to 1880mm.",
      "question": "What are the Toyota RAV4 2027 dimensions?"
    }
  ],
  "fuel_types": [
    "hybrid"
  ],
  "gallery": [
    {
      "caption": "2027 Toyota RAV4 GR Sport",
      "image_url": "https://carsales.pxcrush.net/general/content/24t995eay9zvylstiocrzvf6a.jpg?width=1024&height=683&watermark=837581288"
    }
  ],
  "image_url": "https://carsales.pxcrush.net/car/spec/S000H313.jpg?pxc_size=1200%2c630",
  "make": "toyota",
  "make_name": "Toyota",
  "model": "rav4",
  "model_name": "RAV4",
  "observed_at_ms": 1798474360352,
  "price_max": 73792,
  "price_min": 49744,
  "requested_year": null,
  "review_points": [],
  "seats_max": 5,
  "seats_min": 5,
  "stock": [
    {
      "id": "SHRM-AD-6566475",
      "image_url": "https://carsales.pxcrush.net/carsales/car/cil/0tocs4udkf2rd27fnk86mayi2.jpg?pxc_method=GravityFill&width=480&height=320&watermark=2011603687",
      "price_text": "$55,963",
      "price_type": "Indicative drive away",
      "title": "2027 Toyota RAV4 GXL Auto 2WD",
      "url": "https://www.carsales.com.au/cars/details/2027-toyota-rav4-gxl-auto-2wd/SHRM-AD-6566475/"
    }
  ],
  "stock_status": "Available to order on carsales",
  "title": "Toyota RAV4 2027",
  "url": "https://www.carsales.com.au/research/toyota/rav4/",
  "year": 2027,
  "years": [
    {
      "url": "https://www.carsales.com.au/research/toyota/rav4/2027/",
      "year": 2027
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `price_min` | The lowest indicative price for the model in Australian Dollars (AUD). |
| `price_max` | The highest indicative price for the model in Australian Dollars (AUD). |
| `badges[].name` | The commercial name or trim designation for the specific vehicle badge. |
| `badges[].variant_id` | The unique identifier for the trim variant, used as an input for detailed specification endpoints. |
| `badges[].popular_features` | An array of highlighted equipment and capability features for the trim level. |
| `stock[].id` | The listing identifier for an available vehicle currently listed for sale. |
| `stock[].price_text` | The formatted asking or drive-away price string for the listed vehicle. |
| `years[].year` | A four-digit integer representing an available model year for research. |
| `faqs[].question` | A common consumer query regarding the model's dimensions, maintenance, or specifications. |

### Notes

- The `make` and `model_param` parameters require lowercased slug strings, such as those retrieved from [carsales-com-au/list-models](list-models.md).
- Omit the `year` parameter to return the default current model year displayed on the site.
- Use the returned `badges[].variant_id` value to fetch full equipment details and technical dimensions via [carsales-com-au/variant-specs](variant-specs.md).
- The `stock` array contains a small preview window of active classifieds rather than an exhaustive list of all live vehicles.
- Data comes from carsales.com.au and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsales-com-au/model-overview.json`](../../../catalog/models/carsales-com-au/model-overview.json) · Store page: https://www.sandbase.ai/model/carsales-com-au/model-overview
