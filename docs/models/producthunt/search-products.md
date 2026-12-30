# Product Hunt Search Products API: pricing, parameters and code examples

`producthunt/search-products` · data API · Product Hunt · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/product-hunt.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=producthunt%2Fsearch-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Product Hunt products by keyword query. Get names, taglines, website URLs, review metrics, and follower counts across paginated results.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=producthunt%2Fsearch-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=producthunt%2Fsearch-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "producthunt/search-products", "query": "meeting notetaker"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('producthunt/search-products', {'query': 'meeting notetaker'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("producthunt/search-products", {
  "query": "meeting notetaker"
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
	result, err := c.Run(ctx, "producthunt/search-products", sandbase.Params{
		"query": "meeting notetaker",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/producthunt/search-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string | yes | Query.  |

## Details

This API searches Product Hunt for products matching a keyword query and returns matching items with details like their name, tagline, website, review metrics, and follower counts. It requires a search `query` string and accepts an optional `page` parameter for pagination. Each page returns up to 20 matching product entries.

### Use cases

- Look up a product's Product Hunt slug and official profile link using its brand name.
- Benchmark competing software tools in a category by comparing their rating and total review counts.
- Extract official external website URLs and logo images for tools matching a specific topic.
- Identify inactive or discontinued products by filtering out listings where the online status flag is true.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/producthunt/search-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "meeting notetaker"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `query` | string | Yes | Query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798474170294,
  "page": 1,
  "products": [
    {
      "followers_count": 4094,
      "id": "471885",
      "logo_url": "https://ph-files.imgix.net/1d94b262-dcbf-444d-b187-f25fabb01d54.jpeg",
      "name": "Fathom",
      "no_longer_online": false,
      "rating": 4.95,
      "reviews_count": 316,
      "slug": "fathom",
      "tagline": "AI notetaking that is out of this world.",
      "url": "https://www.producthunt.com/products/fathom",
      "website_url": "https://www.fathom.ai/?utm_campaign=directories&utm_source=producthunt&utm_medium=referral&utm_content=mainlisting"
    }
  ],
  "query": "meeting notetaker"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `observed_at_ms` | Unix timestamp in milliseconds when the search response was generated. |
| `page` | Current page number of the search results. |
| `query` | Keyword search string submitted in the request. |
| `products[].id` | Unique numeric identifier for the product as a string. |
| `products[].name` | Display name of the product. |
| `products[].slug` | URL slug representing the product on Product Hunt. |
| `products[].rating` | Average user review score out of 5. |
| `products[].reviews_count` | Total count of reviews submitted for the product. |
| `products[].followers_count` | Total number of Product Hunt users following the product. |
| `products[].no_longer_online` | Boolean flag indicating if the product has shut down or is no longer accessible. |

### Notes

- Search results return up to 20 products per page, controlled using the `page` integer parameter.
- External links under `website_url` often contain referral and campaign tracking query parameters.
- To browse curated product feeds by topic rather than keyword, use [producthunt/list-category-products](list-category-products.md).
- To inspect daily or historic top-ranked product launches, see [producthunt/get-leaderboard](get-leaderboard.md).
- Data comes from Product Hunt and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/producthunt/search-products.json`](../../../catalog/models/producthunt/search-products.json) · Store page: https://www.sandbase.ai/model/producthunt/search-products
