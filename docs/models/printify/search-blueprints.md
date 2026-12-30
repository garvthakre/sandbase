# Printify POD Product & Search Blueprints API: pricing, parameters and code examples

`printify/search-blueprints` · data API · Printify POD Product & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printify-pod-product.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printify%2Fsearch-blueprints#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding Printify blueprint IDs, blank brands, product slugs, and catalog URLs by keyword or brand.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printify%2Fsearch-blueprints#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printify%2Fsearch-blueprints#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printify/search-blueprints"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printify/search-blueprints', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printify/search-blueprints", {});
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
	result, err := c.Run(ctx, "printify/search-blueprints", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printify/search-blueprints` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `brand` | string |  | Optional brand slug substring filter (e.g. bellacanvas, gildan, generic-brand).  |
| `limit` | number |  | Maximum blueprints to return (default 20).  |
| `query` | string |  | Optional keyword filter across product name, slug, or brand.  |

## Details

This API returns a list of Printify blank product blueprints along with their IDs, brand slugs, and catalog URLs. It accepts optional filters for text search queries, brand slugs, and record limits. It is used to look up base catalog items for print-on-demand product configuration.

### Use cases

- Find blueprint IDs for specific garments to programmatically create print-on-demand items.
- Filter available blank products by manufacturer brand slugs such as Gildan or Bella+Canvas.
- Search product listings by apparel keywords like tank tops, hoodies, or fanny packs.
- Retrieve direct Printify product detail URLs and canonical slugs for catalog syncing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printify/search-blueprints" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand` | string | No | Optional brand slug substring filter (e.g. bellacanvas, gildan, generic-brand). |
| `limit` | number | No | Maximum blueprints to return (default 20). |
| `query` | string | No | Optional keyword filter across product name, slug, or brand. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "blueprints": [
    {
      "brand": "bellacanvas",
      "id": 10,
      "name": "Womens Flowy Racerback Tank",
      "slug": "womens-flowy-racerback-tank",
      "url": "https://printify.com/app/products/10/bellacanvas/womens-flowy-racerback-tank"
    }
  ],
  "matched": 1424,
  "returned": 20,
  "total": 1424,
  "url": "https://printify.com/sitemaps/sitemap/sitemap-blueprints.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `blueprints[]` | List of blank product blueprint records matching the search criteria. |
| `blueprints[].brand` | Slug identifier of the blank product manufacturer or brand. |
| `blueprints[].id` | Unique integer identifier for the product blueprint. |
| `blueprints[].name` | Full display name of the blank product. |
| `blueprints[].slug` | URL-friendly slug representing the product name. |
| `blueprints[].url` | Direct URL to the blueprint on Printify's web application. |
| `matched` | Total number of blueprints matching the applied search parameters. |
| `returned` | Total number of blueprint records included in the current response. |
| `total` | Total count of all blueprint records indexed across the catalog. |
| `url` | Source sitemap XML URL representing the index of blueprint records. |

### Notes

- The limit parameter controls the number of returned records and defaults to 20.
- The query parameter searches substrings across the product name, slug, and brand fields.
- To find valid brand slugs for the brand filter, check [printify/list-brands](list-brands.md).
- Data comes from Printify POD Product & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printify/search-blueprints.json`](../../../catalog/models/printify/search-blueprints.json) · Store page: https://www.sandbase.ai/model/printify/search-blueprints
