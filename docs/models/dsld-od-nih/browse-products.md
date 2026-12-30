# NIH Dietary Supplement Label Database Browse Products API: pricing, parameters and code examples

`dsld-od-nih/browse-products` · data API · NIH Dietary Supplement Label Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-dietary-supplement-label-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dsld-od-nih%2Fbrowse-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate products alphabetically or by a word in the product name without full-text ranking; use search_labels for ingredient or brand filters.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fbrowse-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fbrowse-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dsld-od-nih/browse-products", "method": "by_keyword", "query": "multivitamin"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dsld-od-nih/browse-products', {'method': 'by_keyword', 'query': 'multivitamin'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dsld-od-nih/browse-products", {
  "method": "by_keyword",
  "query": "multivitamin"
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
	result, err := c.Run(ctx, "dsld-od-nih/browse-products", sandbase.Params{
		"method": "by_keyword",
		"query": "multivitamin",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dsld-od-nih/browse-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | A single letter A-Z or `Other` for by_letter; a keyword for by_keyword  |
| `method` | string | yes | `by_letter` or `by_keyword`  |
| `offset` | number |  | Zero-based offset of the first hit; pass `next_offset` from the previous page  |
| `page_size` | number |  | Hits per page (1-100)  |

## Details

The NIH DSLD Browse Products API returns dietary supplement product labels sorted alphabetically by product name. It accepts either a single letter prefix or a substring keyword to filter titles, along with pagination parameters.

### Use cases

- Building an A-to-Z directory index of dietary supplement brand products.
- Finding supplement product labels whose titles contain a target keyword without relevance scoring.
- Collecting direct PDF and thumbnail image links for supplement packaging labels.
- Resolving supplement product names to their unique DSLD identifiers and UPC codes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dsld-od-nih/browse-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"method": "by_keyword", "query": "multivitamin"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `method` | string | Yes | `by_letter` or `by_keyword` |
| `offset` | number | No | Zero-based offset of the first hit; pass `next_offset` from the previous page |
| `page_size` | number | No | Hits per page (1-100) |
| `query` | string | Yes | A single letter A-Z or `Other` for by_letter; a keyword for by_keyword |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "method": "by_keyword",
  "next_offset": 20,
  "observed_at_ms": 1798478793399,
  "offset": 0,
  "page_size": 20,
  "products": [
    {
      "brand_name": "Purely Inspired",
      "dsld_id": 57549,
      "events": [
        {
          "date": "2016-03-24",
          "type": "Date entered into DSLD"
        }
      ],
      "full_name": "100% Vegan Complete MultiVitamin",
      "net_contents": [
        {
          "display": "90 Vegan Tablet(s)",
          "order": 1,
          "quantity": 90,
          "unit": "Vegan Tablet(s)"
        }
      ],
      "pdf_url": "https://api.ods.od.nih.gov/dsld/s3/pdf/57549.pdf",
      "physical_state": {
        "code": "E0155",
        "description": "Tablet or Pill"
      },
      "serving_sizes": [
        {
          "in_sfb": true,
          "max_daily_servings": 1,
          "max_quantity": 3,
          "min_daily_servings": 1,
          "min_quantity": 3,
          "notes": null,
          "order": 1,
          "unit": "Tablet(s)"
        }
      ],
      "thumbnail_url": "https://api.ods.od.nih.gov/dsld/s3/pdf/thumbnails/57549.jpg",
      "upc_sku": "6 31656 60669 0",
      "url": "https://dsld.od.nih.gov/label/57549"
    }
  ],
  "query": "multivitamin",
  "source_url": "https://api.ods.od.nih.gov/dsld/v9/browse-products/?method=by_keyword&q=multivitamin&size=20&from=0",
  "total_count": 2184
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of product labels matching the browse query. |
| `next_offset` | Zero-based offset value to pass in the next request to retrieve the following page. |
| `products[].dsld_id` | Unique numeric identifier for the product label in the DSLD database. |
| `products[].full_name` | Complete commercial name of the dietary supplement as printed on the label. |
| `products[].brand_name` | Brand or manufacturer associated with the supplement. |
| `products[].events[].type` | Label lifecycle status description, such as entry into DSLD or removal from the market. |
| `products[].net_contents[].display` | Human-readable quantity and package unit string. |
| `products[].physical_state.description` | Physical dosage form of the product, such as Tablet or Pill. |
| `products[].pdf_url` | Direct URL to the scanned PDF file of the label. |
| `products[].upc_sku` | Universal Product Code or SKU string from the package, or null if unavailable. |

### Notes

- When using method `by_letter`, query must be a single letter from A to Z, or `Other` to browse products starting with numbers or symbols.
- Results are paginated using `offset` and `page_size`, where `page_size` accepts values between 1 and 100.
- For complex queries involving ingredients or brand filters, use [dsld-od-nih/search-labels](search-labels.md).
- Data comes from NIH Dietary Supplement Label Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dsld-od-nih/browse-products.json`](../../../catalog/models/dsld-od-nih/browse-products.json) · Store page: https://www.sandbase.ai/model/dsld-od-nih/browse-products
