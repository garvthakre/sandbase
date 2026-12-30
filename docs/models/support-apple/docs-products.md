# Apple Support Docs Products API: pricing, parameters and code examples

`support-apple/docs-products` · data API · Apple Support · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-support.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=support-apple%2Fdocs-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List Apple products, IDs, image URLs, and documentation links by category slug and locale. Group models, accessories, and operating systems.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Fdocs-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Fdocs-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "support-apple/docs-products", "category": "iphone"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('support-apple/docs-products', {'category': 'iphone'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("support-apple/docs-products", {
  "category": "iphone"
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
	result, err := c.Run(ctx, "support-apple/docs-products", sandbase.Params{
		"category": "iphone",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/support-apple/docs-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Pattern: ^[a-z]{2,3}-[a-z]{2}$.  |
| `category` | string | yes | Directory category slug, e.g. iphone, ipad, mac, watch, airpods. Pattern: ^[a-z][a-z0-9-]{1,40}$.  |

## Details

This API retrieves products listed under a category in Apple's Manuals, Specs, and Downloads directory. It returns product names, image URLs, support URLs, and product IDs grouped into sections such as models, accessories, and operating systems. Requests require a category slug and optionally accept a locale code.

### Use cases

- Look up a device's numeric product ID to pass into product-specific documentation endpoints.
- List all officially supported accessories associated with a specific Apple hardware category.
- Build a directory of Apple device models categorized by device type.
- Retrieve official thumbnail image URLs and documentation links for Apple products.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/support-apple/docs-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "iphone"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Directory category slug, e.g. iphone, ipad, mac, watch, airpods. Pattern: ^[a-z][a-z0-9-]{1,40}$. |
| `locale` | string | No | Pattern: ^[a-z]{2,3}-[a-z]{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "iphone",
  "groups": [
    {
      "id": "sc_iphone_models",
      "label": "iPhone",
      "products": [
        {
          "image_url": "https://cdsassets.apple.com/content/services/pub/image?productid=301285&size=120x120",
          "name": "iPhone 17e",
          "product_id": "301285",
          "url": "https://support.apple.com/en-us/docs/iphone/301285"
        }
      ]
    }
  ],
  "locale": "en-us",
  "observed_at_ms": 1798474315747,
  "title": "iPhone",
  "total_products": 73,
  "url": "https://support.apple.com/en-us/docs/iphone"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The category slug queried, such as iphone or mac. |
| `locale` | The language and region code used for the query, in lowercase language-region format. |
| `total_products` | The total count of products returned across all groups in the category. |
| `groups[].id` | The internal identifier for the grouping section, such as sc_iphone_models. |
| `groups[].label` | The display name for the group tab. |
| `groups[].products[].name` | The public marketing name of the product or accessory. |
| `groups[].products[].product_id` | The numeric string identifier for the product, required by documentation endpoints. |
| `groups[].products[].image_url` | Direct URL to a 120x120 product thumbnail hosted on Apple's content delivery service. |
| `groups[].products[].url` | The public documentation web page URL for the product on support.apple.com. |
| `observed_at_ms` | Unix timestamp in milliseconds when the category directory was fetched. |

### Notes

- Use the returned `product_id` with [support-apple/product-docs](product-docs.md) to retrieve manuals, specs, and downloads for a specific item.
- Accepted `category` values include slugs such as iphone, ipad, mac, watch, vision, airpods, apple-tv, homepod, ipod, displays, accessories, and software.
- Some returned sections in `groups[]` may contain an empty `products` list if no items are currently cataloged under that tab.
- Data comes from Apple Support and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/support-apple/docs-products.json`](../../../catalog/models/support-apple/docs-products.json) · Store page: https://www.sandbase.ai/model/support-apple/docs-products
