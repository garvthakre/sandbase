# Apple Support Tech Specs API: pricing, parameters and code examples

`support-apple/tech-specs` · data API · Apple Support · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/apple-support.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=support-apple%2Ftech-specs#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Official specifications for one Apple product: capacity, size and weight, display, power and battery (fast-charge requirements), cellular bands, in the box.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Ftech-specs#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=support-apple%2Ftech-specs#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "support-apple/tech-specs", "article_id": "148590"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('support-apple/tech-specs', {'article_id': '148590'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("support-apple/tech-specs", {
  "article_id": "148590"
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
	result, err := c.Run(ctx, "support-apple/tech-specs", sandbase.Params{
		"article_id": "148590",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/support-apple/tech-specs` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Pattern: ^[a-z]{2,3}-[a-z]{2}$.  |
| `section` | string |  | Case-insensitive substring filter on section headings, e.g. 'Power and Battery'. Omit for every section.  |
| `article_id` | string | yes | Numeric id of a tech-specs article, e.g. 148590 (iPhone 18 Pro). Pattern: ^[0-9]{4,12}$.  |

## Details

This API returns parsed technical specifications and footnotes for an Apple hardware product from its official support page. It requires a numeric article ID, with optional parameters to select a language locale or filter sections by heading.

### Use cases

- Extract device dimensions and weights to verify compatibility with cases and mounts.
- Display official storage capacities, finish colors, and in-the-box contents on e-commerce product pages.
- Compare battery runtimes, display parameters, and wireless band support across hardware generations.
- Verify exact device specifications and release years for trade-in and refurbishment grading.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/support-apple/tech-specs" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"article_id": "148590"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `article_id` | string | Yes | Numeric id of a tech-specs article, e.g. 148590 (iPhone 18 Pro). Pattern: ^[0-9]{4,12}$. |
| `locale` | string | No | Pattern: ^[a-z]{2,3}-[a-z]{2}$. |
| `section` | string | No | Case-insensitive substring filter on section headings, e.g. 'Power and Battery'. Omit for every section. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "article_id": "148590",
  "footnotes": [
    {
      "marker": "1",
      "text": "Available space is less and varies due to many factors. A standard configuration uses approximately 12GB to 24GB of space, including iOS 27 with its latest f..."
    }
  ],
  "image_url": "https://cdsassets.apple.com/live/7WUAS350/images/tech-specs/iphone-18-pro.png",
  "locale": "en-us",
  "observed_at_ms": 1798477346082,
  "product": "iPhone 18 Pro",
  "section_filter": null,
  "sections": [
    {
      "entries": [
        {
          "label": null,
          "value": "Black, Silver, Glacier, Burgundy"
        }
      ],
      "footnote_refs": [],
      "heading": "Finish"
    }
  ],
  "title": "iPhone 18 Pro - Tech Specs",
  "url": "https://support.apple.com/en-us/148590",
  "year_introduced": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `product` | Official marketing name of the Apple product. |
| `year_introduced` | Four-digit integer representing the release year of the product. |
| `image_url` | Direct URL to the official product image hosted on Apple's asset CDN. |
| `sections[].heading` | Title of the specification category, such as Finish, Capacity, or Size and Weight. |
| `sections[].entries[].label` | Property name for the specification entry, or null if the entry is an unlabelled bullet. |
| `sections[].entries[].value` | Text description, measurement, or specification detail for the entry. |
| `sections[].footnote_refs[]` | List of string markers that link this section to items in the footnotes array. |
| `footnotes[].text` | Full text of the technical disclaimer or condition corresponding to a footnote marker. |

### Notes

- The article_id must be a 4-to-12-digit numeric string, which can be discovered using [support-apple/product-docs](product-docs.md) or [support-apple/search](search.md).
- Setting section filters headings by case-insensitive substring match; omit the parameter to receive all specification sections.
- observed_at_ms provides the timestamp in Unix epoch milliseconds when the specification data was captured.
- Data comes from Apple Support and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/support-apple/tech-specs.json`](../../../catalog/models/support-apple/tech-specs.json) · Store page: https://www.sandbase.ai/model/support-apple/tech-specs
