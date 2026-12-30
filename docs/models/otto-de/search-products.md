# OTTO Search Products API: pricing, parameters and code examples

`otto-de/search-products` · data API · OTTO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/otto.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=otto-de%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find OTTO products for a query, category, brand or seller, or page through a pasted otto.de search or category url.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=otto-de%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=otto-de%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "otto-de/search-products", "query": "kaffeemaschine"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('otto-de/search-products', {'query': 'kaffeemaschine'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("otto-de/search-products", {
  "query": "kaffeemaschine"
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
	result, err := c.Run(ctx, "otto-de/search-products", sandbase.Params{
		"query": "kaffeemaschine",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/otto-de/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An otto.de search page (/suche/<term>/) or category page; sortiertnach and marke query parameters carry over.  |
| `page` | number |  | Zero-based page.  |
| `sort` | string |  | Sort.  |
| `brand` | string |  | Brand name or slug, e.g. Philips, De'Longhi (de-longhi).  |
| `limit` | number |  | Products per page.  |
| `query` | string |  | Search text, as typed into the OTTO search box (German works best).  |
| `seller` | string |  | Marketplace seller name or slug, e.g. otto, magicholz.  |
| `category` | string |  | Category slug, the last path segment of an OTTO category page, e.g. kaffeemaschinen, kuehlschraenke, sofas.  |

## Details

This API searches product listings on OTTO.de based on text queries, category slugs, brand names, seller slugs, or full OTTO search URLs. It returns matching items with their product IDs, variation IDs, article numbers, and search ranking positions. Search results do not include item prices or inventory status.

### Use cases

- Collecting product and variation IDs for specific search queries on OTTO.de.
- Extracting catalog listings filtered by category slugs, brands, or third-party sellers.
- Monitoring search result positions and organic versus sponsored rankings for target keywords.
- Paginating through existing OTTO.de category or search URLs to build product indexes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/otto-de/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "kaffeemaschine"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand` | string | No | Brand name or slug, e.g. Philips, De'Longhi (de-longhi). |
| `category` | string | No | Category slug, the last path segment of an OTTO category page, e.g. kaffeemaschinen, kuehlschraenke, sofas. |
| `limit` | number | No | Products per page. |
| `page` | number | No | Zero-based page. |
| `query` | string | No | Search text, as typed into the OTTO search box (German works best). |
| `seller` | string | No | Marketplace seller name or slug, e.g. otto, magicholz. |
| `sort` | string | No | Sort. |
| `url` | string | No | An otto.de search page (/suche/<term>/) or category page; sortiertnach and marke query parameters carry over. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": null,
  "category": null,
  "country": "DE",
  "currency": "EUR",
  "display_count": 2712,
  "items": [
    {
      "article_number": "10252319",
      "name": "Kapselmaschine FINESSE friendly TAS162E, intensiverer Kaffee auf Kopfdruck, aus Recyclingmaterial, mehr Intensität per Knopfdruck, schwarz",
      "position": 1,
      "product_id": "1834075885",
      "sponsored": false,
      "url": "https://www.otto.de/p/kapselmaschine-finesse-friendly-tas162e-intensiverer-kaffee-auf-kopfdruck-aus-recyclingmaterial-mehr-intensitaet-per-knopfdruck-schwarz...",
      "variation_id": "1834075886"
    }
  ],
  "limit": 24,
  "observed_at_ms": 1798477270563,
  "page": 0,
  "query": "kaffeemaschine",
  "seller": null,
  "sort": "relevance",
  "total": 3083
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of products matching the search or filter criteria. |
| `display_count` | Number of products accessible across the navigable result set. |
| `page` | Zero-based index of the current results page. |
| `items[].product_id` | The primary unique product identifier string on OTTO. |
| `items[].variation_id` | Unique identifier for the specific variant displayed in search results. |
| `items[].article_number` | Catalog article number assigned to the item. |
| `items[].name` | The full title or description of the product. |
| `items[].position` | One-based ordinal position of the product in the search results. |
| `items[].sponsored` | Boolean flag indicating whether the item is a paid or sponsored listing. |

### Notes

- Pagination uses zero-based indexing via the `page` parameter, with results configurable up to 120 items per page using `limit`.
- Search terms in `query` work best in German, matching the native catalog indexing of OTTO.de.
- Prices, inventory levels, and reviews are not provided in search responses; pass the retrieved IDs to [otto-de/get-product](get-product.md) to fetch these details.
- Data comes from OTTO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/otto-de/search-products.json`](../../../catalog/models/otto-de/search-products.json) · Store page: https://www.sandbase.ai/model/otto-de/search-products
