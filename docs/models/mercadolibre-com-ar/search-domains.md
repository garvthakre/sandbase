# Mercado Libre Argentina Search Domains API: pricing, parameters and code examples

`mercadolibre-com-ar/search-domains` · data API · Mercado Libre Argentina · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mercado-libre-argentina.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mercadolibre-com-ar%2Fsearch-domains#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Mapping a product query or title to the exact Mercado Libre Argentina category ID, domain ID, and inferred brand/spec attributes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mercadolibre-com-ar%2Fsearch-domains#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mercadolibre-com-ar%2Fsearch-domains#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mercadolibre-com-ar/search-domains", "query": "iphone"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mercadolibre-com-ar/search-domains', {'query': 'iphone'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mercadolibre-com-ar/search-domains", {
  "query": "iphone"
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
	result, err := c.Run(ctx, "mercadolibre-com-ar/search-domains", sandbase.Params{
		"query": "iphone",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mercadolibre-com-ar/search-domains` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum domain predictions to return (default 8).  |
| `query` | string | yes | Product keyword or title (e.g. 'iphone', 'notebook', 'zapatillas').  |

## Details

This API predicts target product domains, categories, and catalog attributes for Mercado Libre Argentina based on a search term or product title. It accepts a search keyword and an optional limit on returned results. The response provides structured category and domain identifiers alongside inferred specifications such as brand and model details.

### Use cases

- Mapping external product catalog items to official Mercado Libre Argentina category IDs before listing.
- Extracting standardized brand and technical attributes from unstructured product titles.
- Routing customer search keywords to specific domain filters in e-commerce applications.
- Validating and auto-suggesting categories for user-submitted merchandise titles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mercadolibre-com-ar/search-domains" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "iphone"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum domain predictions to return (default 8). |
| `query` | string | Yes | Product keyword or title (e.g. 'iphone', 'notebook', 'zapatillas'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "domains": [
    {
      "attributes": [
        {
          "id": "BRAND",
          "name": "Marca",
          "value_id": "9344",
          "value_name": "Apple"
        }
      ],
      "category_id": "MLA1055",
      "category_name": "Celulares y Smartphones",
      "domain_id": "MLA-CELLPHONES",
      "domain_name": "Celulares"
    }
  ],
  "query": "iphone",
  "returned": 1,
  "site_id": "MLA",
  "url": "https://api.mercadolibre.com/sites/MLA/domain_discovery/search?q=iphone&limit=8"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `domains[].category_id` | Unique identifier for the predicted Mercado Libre Argentina category, prefixed with MLA. |
| `domains[].category_name` | Display name of the predicted category. |
| `domains[].domain_id` | Identifier for the predicted product domain. |
| `domains[].domain_name` | Display name of the predicted product domain. |
| `domains[].attributes[].id` | Identifier code for the inferred product attribute, such as BRAND. |
| `domains[].attributes[].name` | Display name of the inferred product attribute. |
| `domains[].attributes[].value_name` | Predicted value for the attribute extracted from the query. |
| `query` | Input search keyword or product title submitted in the request. |
| `returned` | Total number of domain predictions returned in the response array. |

### Notes

- The limit parameter controls the maximum number of domain predictions returned and defaults to 8.
- Predictions and language attributes are specific to the Mercado Libre Argentina marketplace (site ID MLA).
- Predicted category IDs can be queried in [mercadolibre-com-ar/get-category](get-category.md) to retrieve full category tree details.
- Data comes from Mercado Libre Argentina and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mercadolibre-com-ar/search-domains.json`](../../../catalog/models/mercadolibre-com-ar/search-domains.json) · Store page: https://www.sandbase.ai/model/mercadolibre-com-ar/search-domains
