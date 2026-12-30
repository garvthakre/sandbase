# carsales.com.au Stock For Sale API: pricing, parameters and code examples

`carsales-com-au/stock-for-sale` · data API · carsales.com.au · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/carsales-com-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=carsales-com-au%2Fstock-for-sale#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

A quick look at what is for sale for a make/model with real listing ids; takes display names (`Toyota`, `RAV4`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Fstock-for-sale#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=carsales-com-au%2Fstock-for-sale#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "carsales-com-au/stock-for-sale", "make": "toyota", "model_param": "RAV4"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('carsales-com-au/stock-for-sale', {'make': 'toyota', 'model_param': 'RAV4'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("carsales-com-au/stock-for-sale", {
  "make": "toyota",
  "model_param": "RAV4"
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
	result, err := c.Run(ctx, "carsales-com-au/stock-for-sale", sandbase.Params{
		"make": "toyota",
		"model_param": "RAV4",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/carsales-com-au/stock-for-sale` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `make` | string | yes | Make display name, e.g. `Toyota`.  |
| `model_param` | string | yes | Model display name, e.g. `RAV4`.  |

## Details

This API returns a representative sample of active marketplace listings for a specified vehicle make and model on carsales.com.au. It requires the make name and model name as input parameters.

### Use cases

- Displaying live example inventory alongside vehicle review or specification pages.
- Retrieving active listing IDs and URLs to link users directly to carsales detail pages.
- Sampling current asking prices and price disclosure terms for a given model.
- Extracting representative vehicle photos and trim titles for recently listed cars.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/carsales-com-au/stock-for-sale" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"make": "toyota", "model_param": "RAV4"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `make` | string | Yes | Make display name, e.g. `Toyota`. |
| `model_param` | string | Yes | Model display name, e.g. `RAV4`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 16,
  "country": "AU",
  "currency": "AUD",
  "items": [
    {
      "id": "OAG-AD-26431511",
      "image_url": "https://carsales.pxcrush.net/carsales//car/dealer/a8e316ec4eddcc41496d8436da33bcca.jpg?pxc_method=crop&height=294&width=440",
      "make": "Toyota",
      "model": "RAV4",
      "price_text": "$40,990",
      "price_type": "Excl. Govt. Charges",
      "title": "2022 Toyota RAV4 Edge Auto eFour",
      "url": "https://www.carsales.com.au/cars/details/x/OAG-AD-26431511",
      "year": 2022
    }
  ],
  "make": "toyota",
  "model": "RAV4",
  "observed_at_ms": 1798474360664
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of vehicle listings returned in the current stock sample. |
| `country` | Two-letter ISO country code for the marketplace region, such as AU. |
| `currency` | Three-letter currency code applied to the listings, such as AUD. |
| `items[].id` | The unique marketplace listing identifier, such as OAG-AD-26431511. |
| `items[].title` | Full listing headline, typically including year, make, model, trim, and transmission. |
| `items[].price_text` | Advertised listing price formatted as a string with currency symbol and thousands separator. |
| `items[].price_type` | The price qualification condition, such as Excl. Govt. Charges. |
| `items[].url` | Direct URL to the vehicle's detail page on carsales.com.au. |
| `items[].year` | The model or registration year of the vehicle as an integer. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the data was retrieved. |

### Notes

- This endpoint provides a fixed preview of available stock rather than an exhaustive or filterable search index.
- Inputs require display names for `make` and `model_param`; supported values can be referenced via [carsales-com-au/list-makes](list-makes.md) and [carsales-com-au/list-models](list-models.md).
- Price values are delivered as formatted text strings rather than raw numeric values.
- Data comes from carsales.com.au and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/carsales-com-au/stock-for-sale.json`](../../../catalog/models/carsales-com-au/stock-for-sale.json) · Store page: https://www.sandbase.ai/model/carsales-com-au/stock-for-sale
