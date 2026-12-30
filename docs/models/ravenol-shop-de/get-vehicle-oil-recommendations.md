# Ravenol Shop Get Vehicle Oil Recommendations API: pricing, parameters and code examples

`ravenol-shop-de/get-vehicle-oil-recommendations` · data API · Ravenol Shop · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ravenol-shop.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ravenol-shop-de%2Fget-vehicle-oil-recommendations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After find_vehicle_types: which RAVENOL oils and fluids the shop recommends for a specific engine type, with fill quantities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Fget-vehicle-oil-recommendations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ravenol-shop-de%2Fget-vehicle-oil-recommendations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ravenol-shop-de/get-vehicle-oil-recommendations", "type_id": "3e146219df00e5f8"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ravenol-shop-de/get-vehicle-oil-recommendations', {'type_id': '3e146219df00e5f8'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ravenol-shop-de/get-vehicle-oil-recommendations", {
  "type_id": "3e146219df00e5f8"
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
	result, err := c.Run(ctx, "ravenol-shop-de/get-vehicle-oil-recommendations", sandbase.Params{
		"type_id": "3e146219df00e5f8",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ravenol-shop-de/get-vehicle-oil-recommendations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type_id` | string | yes | 16-hex engine type id from find_vehicle_types, e.g. 5aab34965756be00. Pattern: ^[0-9a-fA-F]{16}$.  |

## Details

This API retrieves vehicle fluid and lubricant recommendations for a specified engine type. It returns required fill quantities, service intervals, and suitable RAVENOL products grouped by vehicle component such as the engine, gearbox, or brake system. Requests require a 16-character hexadecimal engine type identifier.

### Use cases

- Look up recommended motor oil grades and required service capacities for a specific car model.
- Determine which transmission fluid and fill volumes are required for a gearbox service.
- Check recommended brake fluid types and maintenance replacement intervals for a vehicle.
- Retrieve product order numbers and direct shop URLs for fluids matched to an engine type.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ravenol-shop-de/get-vehicle-oil-recommendations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"type_id": "3e146219df00e5f8"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `type_id` | string | Yes | 16-hex engine type id from find_vehicle_types, e.g. 5aab34965756be00. Pattern: ^[0-9a-fA-F]{16}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "components": [
    {
      "fill_quantities": [
        "(gesamt) 4 Liter (Servicebefüllung)"
      ],
      "name": "Motor CUKB",
      "notes": [],
      "products": [
        {
          "article_id": 407,
          "badges": [
            "TIPP!"
          ],
          "base_price": 19.62,
          "base_unit": "1 Liter",
          "currency": "EUR",
          "description": null,
          "image_url": "https://www.ravenol-shop.de/media/image/b7/1d/e2/1141091-004-Motoroel-RUP-5w40-Racing-oel-vollsynthetisch_200x200.jpg",
          "ordernumber": "1141091-004",
          "pack_sizes": [],
          "price_from": 78.49,
          "title": "RAVENOL RUP Racing Ultra Performance SAE 5W-40",
          "unit_content": "4 Liter",
          "unit_text": "4 Liter (19,62 € * / 1 Liter)",
          "url": "https://www.ravenol-shop.de/motoroel/5w-40/ravenol-rup-5w40-racing"
        }
      ],
      "usage": "Normal"
    }
  ],
  "count": 7,
  "observed_at_ms": 1798474271403,
  "title": "Auswahlhilfe für Volkswagen (VW) (BRA), Golf VII 1.4 GTE Hybrid, 2017 - 2020",
  "type_id": "3e146219df00e5f8",
  "url": "https://www.ravenol-shop.de/oil_finder/productList/type/3e146219df00e5f8",
  "vehicle": {
    "brand": "Volkswagen (VW) (BRA)",
    "model": "Golf VII, 5G (2012- )",
    "type": "Golf VII 1.4 GTE Hybrid",
    "years": "2017 - 2020"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `vehicle.brand` | Vehicle manufacturer name, such as 'Volkswagen (VW) (BRA)'. |
| `vehicle.model` | Vehicle model series and chassis code designation. |
| `components[].name` | Name of the vehicle system or component, such as the specific engine code or gearbox. |
| `components[].fill_quantities[]` | Fluid capacity description and volume in liters, distinguishing between service fills and dry fills. |
| `components[].notes[]` | Service notes, inspection instructions, or maintenance intervals associated with the component. |
| `components[].products[].article_id` | Internal numeric identifier for the recommended product. |
| `components[].products[].ordernumber` | Manufacturer catalog or order number for the specific product package. |
| `components[].products[].price_from` | Starting gross price for the product package in the currency designated by currency. |
| `components[].products[].base_price` | Unit price per standard measure, such as cost per liter, or null if not applicable. |
| `components[].products[].unit_content` | Package volume or quantity, such as '4 Liter' or '1 Liter'. |

### Notes

- The type_id input must be a 16-character hexadecimal string obtained from [ravenol-shop-de/find-vehicle-types](find-vehicle-types.md).
- Components requiring manufacturer-restricted or special fluids may return service instructions in notes while leaving the products array empty.
- Product details such as article_id and ordernumber can be used to query additional product attributes with [ravenol-shop-de/get-product](get-product.md).
- Data comes from Ravenol Shop and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ravenol-shop-de/get-vehicle-oil-recommendations.json`](../../../catalog/models/ravenol-shop-de/get-vehicle-oil-recommendations.json) · Store page: https://www.sandbase.ai/model/ravenol-shop-de/get-vehicle-oil-recommendations
