# Apple Support Article API: pricing, parameters and code examples

`support-apple/article` · data API · Apple Support · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-support.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=support-apple%2Farticle#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the full text of a support article by numeric id (from `search`, `product_docs` or a pasted support.apple.com URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Farticle#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Farticle#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "support-apple/article", "article_id": "102574", "locale": "en-us"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('support-apple/article', {'article_id': '102574', 'locale': 'en-us'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("support-apple/article", {
  "article_id": "102574",
  "locale": "en-us"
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
	result, err := c.Run(ctx, "support-apple/article", sandbase.Params{
		"article_id": "102574",
		"locale": "en-us",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/support-apple/article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A support.apple.com article URL such as https://support.apple.com/en-us/102574; the locale and id are taken from the path.  |
| `locale` | string |  | Locale path prefix (en-us, en-gb, de-de, ja-jp, ...). Pattern: ^[a-z]{2,3}-[a-z]{2}$.  |
| `article_id` | string |  | Numeric article id (102574) or legacy HT id (HT201296). Either this or `url`. Pattern: ^(HT)?[0-9]{4,12}$.  |

## Details

This API retrieves the full content of an Apple Support article structured as ordered content blocks such as headings and paragraphs, along with article metadata. It requires either an article identifier with an optional locale or a direct support.apple.com article URL.

### Use cases

- Ingesting step-by-step troubleshooting guides into internal customer support knowledge bases.
- Tracking revisions and published updates to official Apple device service documentation.
- Extracting hardware compatibility lists and recommended accessory links for specific Apple products.
- Rendering structured documentation within third-party IT management and repair technician tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/support-apple/article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"article_id": "102574", "locale": "en-us"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article_id` | string | No | Numeric article id (102574) or legacy HT id (HT201296). Either this or `url`. Pattern: ^(HT)?[0-9]{4,12}$. |
| `locale` | string | No | Locale path prefix (en-us, en-gb, de-de, ja-jp, ...). Pattern: ^[a-z]{2,3}-[a-z]{2}$. |
| `url` | string | No | A support.apple.com article URL such as https://support.apple.com/en-us/102574; the locale and id are taken from the path. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article_id": "102574",
  "blocks": [
    {
      "level": 1,
      "text": "Fast charge your iPhone",
      "type": "heading"
    }
  ],
  "canonical_url": "https://support.apple.com/en-us/102574",
  "content_type": "AC",
  "description": "Find out what you need to fast charge your iPhone.",
  "links": [
    {
      "href": "https://www.apple.com/shop/product/mw493am/a/60w-usb-c-charge-cable-1-m",
      "text": "USB-C cable"
    }
  ],
  "locale": "en-us",
  "observed_at_ms": 1798477342850,
  "products": [
    "iPhone 13 mini"
  ],
  "published_date": "2026-10-22",
  "requested_id": "102574",
  "status": "unarchived",
  "subheader": "Find out what you need to fast charge your iPhone.",
  "title": "Fast charge your iPhone",
  "url": "https://support.apple.com/en-us/102574",
  "version": "9.0.0.0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `article_id` | Resolved unique identifier for the support article. |
| `title` | Main headline of the support article. |
| `blocks[]` | Ordered list of structured content sections that make up the article body. |
| `blocks[].type` | Classification of the content block, such as heading or paragraph. |
| `blocks[].text` | Text content contained within the block. |
| `blocks[].level` | Heading depth level, populated when the block type is a heading. |
| `products[]` | Names of Apple devices or operating systems covered by the article. |
| `links[]` | List of URLs and their anchor text referenced throughout the article. |
| `published_date` | Date the article version was published, formatted as YYYY-MM-DD. |
| `observed_at_ms` | Unix timestamp in milliseconds when the page data was recorded. |

### Notes

- You can request an article using either standard numeric IDs (e.g., `102574`) or legacy identifiers prefixed with `HT` (e.g., `HT201296`).
- If you supply a full support.apple.com URL via the `url` parameter, the API extracts the `locale` and `article_id` directly from the path.
- To locate article IDs by keyword query, use [support-apple/search](search.md) or browse by hardware model using [support-apple/product-docs](product-docs.md).
- For tabular hardware specification sheets instead of narrative guide blocks, use [support-apple/tech-specs](tech-specs.md).
- Data comes from Apple Support and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/support-apple/article.json`](../../../catalog/models/support-apple/article.json) · Store page: https://www.sandbase.ai/model/support-apple/article
