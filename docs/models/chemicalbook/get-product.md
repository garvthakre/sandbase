# ChemicalBook Chemical & CAS Database Get Product API: pricing, parameters and code examples

`chemicalbook/get-product` · data API · ChemicalBook Chemical & CAS Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chemicalbook-chemical-cas-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=chemicalbook%2Fget-product#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading ChemicalBook's product property sheet for a known CBNumber returned by search_chemicals.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=chemicalbook%2Fget-product#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=chemicalbook%2Fget-product#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "chemicalbook/get-product", "cb_number": "CB5114818"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('chemicalbook/get-product', {'cb_number': 'CB5114818'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("chemicalbook/get-product", {
  "cb_number": "CB5114818"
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
	result, err := c.Run(ctx, "chemicalbook/get-product", sandbase.Params{
		"cb_number": "CB5114818",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/chemicalbook/get-product` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cb_number` | string | yes | ChemicalBook product identifier (e.g. 'CB5114818'). Pattern: ^CB[0-9]{4,12}$.  |

## Details

This API retrieves detailed product properties for a chemical compound from ChemicalBook using its unique CBNumber. It returns core chemical identifiers—including the product name and CAS number—along with recorded physicochemical measurements and a direct reference link. Input is provided as a single CBNumber identifier.

### Use cases

- Retrieving physicochemical measurements like melting point, boiling point, and density for research reports.
- Mapping ChemicalBook CBNumber identifiers to standardized CAS registry numbers.
- Populating compound specification sheets within chemical inventory and lab management systems.
- Fetching direct links to authoritative ChemicalBook product property pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/chemicalbook/get-product" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"cb_number": "CB5114818"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cb_number` | string | Yes | ChemicalBook product identifier (e.g. 'CB5114818'). Pattern: ^CB[0-9]{4,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "cas_number": "50-78-2",
  "cb_number": "CB5114818",
  "name": "Acetylsalicylic acid",
  "properties": [
    {
      "name": "Melting point",
      "value": "134-136 °C (lit.)"
    }
  ],
  "url": "https://www.chemicalbook.com/ChemicalProductProperty_EN_CB5114818.htm"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `cas_number` | The official CAS Registry Number assigned to the chemical compound (e.g., '50-78-2'). |
| `cb_number` | The ChemicalBook product identifier matching the query. |
| `name` | The primary chemical or trade name of the product. |
| `properties[]` | A list of physical and chemical property records available for the product. |
| `properties[].name` | The name of the chemical or physical property, such as 'Melting point' or 'Density'. |
| `properties[].value` | The recorded measurement or estimate for the property, often including units and source annotations. |
| `url` | The full web URL for the product's property page on ChemicalBook. |

### Notes

- The `cb_number` parameter must follow the pattern `^CB[0-9]{4,12}$`, consisting of the prefix 'CB' followed by 4 to 12 digits.
- To look up a CBNumber by keyword or compound name, first query [chemicalbook/search-chemicals](search-chemicals.md).
- If you only have a CAS registry number, use [chemicalbook/get-cas](get-cas.md) instead.
- Data comes from ChemicalBook Chemical & CAS Database and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/chemicalbook/get-product.json`](../../../catalog/models/chemicalbook/get-product.json) · Store page: https://www.sandbase.ai/model/chemicalbook/get-product
