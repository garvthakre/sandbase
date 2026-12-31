# Amazon México Product Search API: pricing, parameters and code examples

`amazon-com-mx/search` · data API · Amazon México · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/amazon-m-xico.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=amazon-com-mx%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find ASINs for product, offers or prices; use node (from a category URL's node= or a best-seller rank link) for category listings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=amazon-com-mx%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "amazon-com-mx/search", "query": "licuadora"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('amazon-com-mx/search', {'query': 'licuadora'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("amazon-com-mx/search", {
  "query": "licuadora"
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
	result, err := c.Run(ctx, "amazon-com-mx/search", sandbase.Params{
		"query": "licuadora",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/amazon-com-mx/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `node` | string |  | Browse node id (rh=n:{node}), e.g. 9482610011 for Hogar y Cocina. Pattern: ^[0-9]{1,20}$.  |
| `page` | number |  | Page.  |
| `sort` | string |  | Sort order (s=). Default: Amazon's relevance.  |
| `index` | string |  | Search index alias (i=), e.g. kitchen, electronics, aps. Optional. Pattern: ^[a-z0-9-]{1,40}$.  |
| `query` | string |  | Keyword query (k=).  |

## Details

This API searches Amazon.com.mx and returns search result cards including ASINs, prices in MXN, ratings, and listing URLs. Requests require a keyword query, a category browse node ID, or both, with optional index and sort parameters. Each call returns one page containing organic and sponsored product listings.

### Use cases

- Find ASINs matching target search terms to feed into product or price lookups.
- Extract current search result listings and rankings within specific Amazon Mexico browse nodes.
- Track competitor search ad visibility by filtering for sponsored items in keyword results.
- Monitor displayed MXN price points and rating counts across category search pages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/amazon-com-mx/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "licuadora"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `index` | string | No | Search index alias (i=), e.g. kitchen, electronics, aps. Optional. Pattern: ^[a-z0-9-]{1,40}$. |
| `node` | string | No | Browse node id (rh=n:{node}), e.g. 9482610011 for Hogar y Cocina. Pattern: ^[0-9]{1,20}$. |
| `page` | number | No | Page. |
| `query` | string | No | Keyword query (k=). |
| `sort` | string | No | Sort order (s=). Default: Amazon's relevance. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 55,
  "country": "MX",
  "has_more": true,
  "index": null,
  "next_page": 2,
  "node": null,
  "observed_at_ms": 1798477173802,
  "page": 1,
  "query": "licuadora",
  "results": [
    {
      "asin": "B0F81KXHQT",
      "image_url": "https://m.media-amazon.com/images/I/51tdQ0+9aQL._AC_UL320_.jpg",
      "price": {
        "amount": 1914.2,
        "currency": "MXN",
        "display": "$1,914.20"
      },
      "rating": 4.8,
      "rating_count": 653,
      "sponsored": true,
      "title": "Anuncio patrocinado: Ninja Licuadora Profesional Plus 1400W Helado y Smoothies Gris BN701LAA",
      "url": "https://www.amazon.com.mx/dp/B0F81KXHQT"
    }
  ],
  "sort": null,
  "url": "https://www.amazon.com.mx/s?k=licuadora"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of product results returned on the current response page. |
| `has_more` | A boolean indicating whether additional pages of search results exist. |
| `next_page` | The integer page number to supply in the subsequent request to fetch the next set of results. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the search data was captured. |
| `results[].asin` | The Amazon Standard Identification Number identifying the product listing. |
| `results[].price.amount` | The numeric product price expressed in Mexican pesos (MXN). |
| `results[].rating` | The average customer review rating out of 5 stars. |
| `results[].rating_count` | The total number of customer ratings recorded for the product. |
| `results[].sponsored` | A boolean indicating whether the result card is an ad placement rather than an organic listing. |
| `results[].url` | The canonical product detail page URL on amazon.com.mx. |

### Notes

- You must supply at least one of `query` or `node`; `node` must be a numeric string extracted from category or browse URLs.
- Pagination is handled via the `page` integer parameter, with availability indicated by `has_more` and `next_page`.
- Use the extracted ASIN values with [amazon-com-mx/product](product.md) or [amazon-com-mx/prices](prices.md) to retrieve full listing specifications and price histories.
- Data comes from Amazon México and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/amazon-com-mx/search.json`](../../../catalog/models/amazon-com-mx/search.json) · Store page: https://www.sandbase.ai/model/amazon-com-mx/search
