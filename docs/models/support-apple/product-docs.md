# Apple Support Product Docs API: pricing, parameters and code examples

`support-apple/product-docs` · data API · Apple Support · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-support.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=support-apple%2Fproduct-docs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Given a docs product_id (from `docs_products`), get the tech_specs article_id and the official document links for that product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Fproduct-docs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Fproduct-docs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "support-apple/product-docs", "category": "iphone", "product_id": "301285"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('support-apple/product-docs', {'category': 'iphone', 'product_id': '301285'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("support-apple/product-docs", {
  "category": "iphone",
  "product_id": "301285"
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
	result, err := c.Run(ctx, "support-apple/product-docs", sandbase.Params{
		"category": "iphone",
		"product_id": "301285",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/support-apple/product-docs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Pattern: ^[a-z]{2,3}-[a-z]{2}$.  |
| `category` | string | yes | Pattern: ^[a-z][a-z0-9-]{1,40}$.  |
| `product_id` | string | yes | Directory product id, e.g. 301316 (iPhone 18 Pro). Pattern: ^[0-9]{3,12}$.  |

## Details

This API returns documentation, manuals, technical specification links, and metadata for a specific Apple product from the Apple Support directory. It requires a numeric product identifier and category slug, with an optional locale string.

### Use cases

- Locate official user guides and repair manuals for a specific hardware model.
- Fetch the technical specifications article ID to pull detailed device attributes from related endpoints.
- Display official device preview images and release years in hardware inventory systems.
- Collect direct PDF download links for regulatory and safety documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/support-apple/product-docs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "iphone", "product_id": "301285"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | Pattern: ^[a-z][a-z0-9-]{1,40}$. |
| `locale` | string | No | Pattern: ^[a-z]{2,3}-[a-z]{2}$. |
| `product_id` | string | Yes | Directory product id, e.g. 301316 (iPhone 18 Pro). Pattern: ^[0-9]{3,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "iphone",
  "documents": [
    {
      "article_id": null,
      "kind": "guide",
      "section": "Documents",
      "title": "iPhone User Guide",
      "url": "https://support.apple.com/en-us/guide/iphone/welcome/27/ios/27"
    }
  ],
  "image_url": "https://cdsassets.apple.com/content/services/pub/image?productid=301285&size=240x240",
  "locale": "en-us",
  "name": "iPhone 17e",
  "observed_at_ms": 1798474318553,
  "product_id": "301285",
  "tech_specs": {
    "article_id": "126470",
    "url": "https://support.apple.com/en-us/126470"
  },
  "url": "https://support.apple.com/en-us/docs/iphone/301285",
  "year_introduced": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Official marketing name of the product. |
| `year_introduced` | Four-digit integer representing the year the product was released. |
| `product_id` | Directory product identifier matching the requested ID. |
| `image_url` | Direct URL to the official product thumbnail image. |
| `tech_specs.article_id` | Article identifier for the product's official technical specifications page. |
| `documents[].title` | Title of the documentation item, repair manual, or guide. |
| `documents[].kind` | Document type classification, such as 'guide', 'article', or 'pdf'. |
| `documents[].url` | Direct web or download link for the documentation asset. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the product data was retrieved. |

### Notes

- Valid `product_id` and `category` values can be discovered using [support-apple/docs-products](docs-products.md).
- The `documents[].article_id` property contains a string ID for support articles and manuals, but is null for web guides and direct PDF links.
- You can pass `tech_specs.article_id` into [support-apple/article](article.md) or [support-apple/tech-specs](tech-specs.md) to retrieve complete specification details.
- Data comes from Apple Support and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/support-apple/product-docs.json`](../../../catalog/models/support-apple/product-docs.json) · Store page: https://www.sandbase.ai/model/support-apple/product-docs
