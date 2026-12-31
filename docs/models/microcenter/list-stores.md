# Micro Center US Store Locations API: pricing, parameters and code examples

`microcenter/list-stores` · data API · Micro Center US · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/micro-center-us.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=microcenter%2Flist-stores#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find the store_id for a city before calling search_products, lookup_by_sku or get_product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=microcenter%2Flist-stores#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=microcenter%2Flist-stores#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "microcenter/list-stores"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('microcenter/list-stores', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("microcenter/list-stores", {});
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
	result, err := c.Run(ctx, "microcenter/list-stores", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/microcenter/list-stores` with the body above minus `model`.

## Details

This API returns the full directory of Micro Center store locations across the United States, including physical branches and the online shippable items pseudo-store. It requires no request parameters. The resulting identifiers can be used to scope inventory and product queries to specific locations.

### Use cases

- Finding the store identifier for a specific city to check localized product stock.
- Populating a store selector dropdown in an inventory tracking interface.
- Obtaining the shippable pseudo-store ID (029) to query nationwide delivery availability.
- Mapping city and state names to valid store IDs for automated search workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/microcenter/list-stores" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 32,
  "observed_at_ms": 1798474044886,
  "stores": [
    {
      "kind": "store",
      "name": "Phoenix",
      "state": "AZ",
      "store_id": "205"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of store entries returned in the response. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the store directory was captured. |
| `stores[]` | Array of store location objects containing identifiers and regional details. |
| `stores[].kind` | The category of the location entry, such as "store". |
| `stores[].name` | The city or market name designating the store branch. |
| `stores[].state` | The two-letter US state postal code where the store is located. |
| `stores[].store_id` | The unique numerical string ID assigned to the store. |

### Notes

- This endpoint accepts an empty request body and does not support pagination or filtering parameters.
- Results include physical retail locations as well as pseudo-store ID "029" for general shippable inventory.
- Pass the returned `store_id` into [microcenter/search-products](search-products.md) or [microcenter/lookup-by-sku](lookup-by-sku.md) to inspect store-specific pricing and availability.
- Data comes from Micro Center US and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/microcenter/list-stores.json`](../../../catalog/models/microcenter/list-stores.json) · Store page: https://www.sandbase.ai/model/microcenter/list-stores
