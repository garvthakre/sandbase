# ChemicalBook Chemical & CAS Database Search Chemicals API: pricing, parameters and code examples

`chemicalbook/search-chemicals` · data API · ChemicalBook Chemical & CAS Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chemicalbook-chemical-cas-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=chemicalbook%2Fsearch-chemicals#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding a compound's CBNumber, CAS registry number, molecular formula, and formula weight on ChemicalBook.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=chemicalbook%2Fsearch-chemicals#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=chemicalbook%2Fsearch-chemicals#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "chemicalbook/search-chemicals", "keyword": "aspirin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('chemicalbook/search-chemicals', {'keyword': 'aspirin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("chemicalbook/search-chemicals", {
  "keyword": "aspirin"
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
	result, err := c.Run(ctx, "chemicalbook/search-chemicals", sandbase.Params{
		"keyword": "aspirin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/chemicalbook/search-chemicals` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum results to return (default 10, max 50).  |
| `keyword` | string | yes | Chemical name, CAS number, or formula (e.g. 'aspirin', '50-78-2', 'caffeine').  |

## Details

This API searches the ChemicalBook catalog using a chemical name, CAS registry number, or molecular formula. It returns a list of matching compounds with identifiers like CBNumber and CAS number, alongside molecular formulas, formula weights, and page URLs.

### Use cases

- Resolving common chemical names to standardized CAS registry numbers.
- Looking up ChemicalBook CBNumber identifiers for catalog integration.
- Checking molecular formulas and formula weights for specific compounds.
- Obtaining product identifiers to retrieve detailed chemical properties using [chemicalbook/get-product](get-product.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/chemicalbook/search-chemicals" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "aspirin"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | Yes | Chemical name, CAS number, or formula (e.g. 'aspirin', '50-78-2', 'caffeine'). |
| `limit` | number | No | Maximum results to return (default 10, max 50). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "keyword": "aspirin",
  "results": [
    {
      "cas_number": "50-78-2",
      "cas_url": "https://www.chemicalbook.com/CASEN_50-78-2.htm",
      "cb_number": "CB5114818",
      "formula_weight": "180.16",
      "molecular_formula": "C9H8O4",
      "name": "aspirin",
      "product_url": "https://www.chemicalbook.com/ChemicalProductProperty_EN_CB5114818.htm"
    }
  ],
  "url": "https://www.chemicalbook.com/Search_EN.aspx?keyword=aspirin"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `keyword` | The search query string submitted in the request. |
| `results[]` | List of matching chemical records returned by the search. |
| `results[].cas_number` | The CAS registry number of the compound, or null if not indexed. |
| `results[].cas_url` | URL pointing to the compound's CAS registry page on ChemicalBook, or null if unavailable. |
| `results[].cb_number` | ChemicalBook internal product identifier (CBNumber). |
| `results[].formula_weight` | The formula weight of the chemical as a string in g/mol, or null if not listed. |
| `results[].molecular_formula` | The chemical formula of the compound, or null if missing. |
| `results[].name` | The name or catalog title assigned to the chemical entry. |
| `results[].product_url` | URL to the detailed chemical product property page on ChemicalBook. |
| `url` | The direct ChemicalBook search results URL for the query. |

### Notes

- The `limit` parameter accepts an integer between 1 and 50, defaulting to 10.
- Input keywords accept chemical names (e.g., 'aspirin'), CAS numbers (e.g., '50-78-2'), or molecular formulas.
- Fields such as `cas_number`, `formula_weight`, and `molecular_formula` return `null` for secondary or supplier-specific product variants.
- Use the returned `cb_number` with [chemicalbook/get-product](get-product.md) to look up full chemical specifications and supplier details.
- Data comes from ChemicalBook Chemical & CAS Database and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/chemicalbook/search-chemicals.json`](../../../catalog/models/chemicalbook/search-chemicals.json) · Store page: https://www.sandbase.ai/model/chemicalbook/search-chemicals
