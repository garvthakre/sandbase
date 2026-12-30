# NIH Dietary Supplement Label Database Brand Products API: pricing, parameters and code examples

`dsld-od-nih/brand-products` · data API · NIH Dietary Supplement Label Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-dietary-supplement-label-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dsld-od-nih%2Fbrand-products#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List a brand's catalogue after finding the exact `brand_name` in search_labels or browse_brands.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fbrand-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fbrand-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dsld-od-nih/brand-products", "brand": "Nature'\''s Way"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dsld-od-nih/brand-products', {'brand': "Nature's Way"})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dsld-od-nih/brand-products", {
  "brand": "Nature's Way"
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
	result, err := c.Run(ctx, "dsld-od-nih/brand-products", sandbase.Params{
		"brand": "Nature's Way",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dsld-od-nih/brand-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `brand` | string | yes | Brand name as DSLD spells it, e.g. `Nature's Way` (find it with browse_brands)  |
| `offset` | number |  | Zero-based offset of the first hit; pass `next_offset` from the previous page  |
| `page_size` | number |  | Hits per page (1-50)  |

## Details

This endpoint returns a paginated list of dietary supplement label summaries associated with a specific brand from the DSLD database. It requires an exact brand name string, matching the primary brand as well as associated sub-brands. Requests can be paginated using zero-based offset and page size parameters.

### Use cases

- Exporting the entire product catalog and label history for a specific supplement manufacturer.
- Auditing off-market status and historical label entries across a brand's product line.
- Retrieving direct links to PDF label files and product thumbnails for brand inventory displays.
- Analyzing common ingredient groups and claim types utilized across a specific brand's offerings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dsld-od-nih/brand-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"brand": "Nature's Way"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand` | string | Yes | Brand name as DSLD spells it, e.g. `Nature's Way` (find it with browse_brands) |
| `offset` | number | No | Zero-based offset of the first hit; pass `next_offset` from the previous page |
| `page_size` | number | No | Hits per page (1-50) |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": "Nature's Way",
  "labels": [
    {
      "brand_name": "Nature's Way",
      "claims": [
        {
          "code": "P0115",
          "description": "All Other"
        }
      ],
      "dsld_id": 17949,
      "entry_date": "2013-01-25",
      "events": [
        {
          "date": "2014-12-05",
          "type": "Off Market"
        }
      ],
      "full_name": "Urinary With Cranberry",
      "ingredients": [
        {
          "category": "other",
          "ingredient_group": "Calories",
          "ingredient_id": 284519,
          "name": "Calories",
          "notes": null,
          "unii_code": null
        }
      ],
      "net_contents": [
        {
          "display": "100 Capsule(s)",
          "order": 1,
          "quantity": 100,
          "unit": "Capsule(s)"
        }
      ],
      "off_market": true,
      "pdf_url": "https://api.ods.od.nih.gov/dsld/s3/pdf/17949.pdf",
      "physical_state": {
        "code": "E0159",
        "description": "Capsule"
      },
      "product_type": {
        "code": "A1306",
        "description": "Botanical"
      },
      "thumbnail_url": "https://api.ods.od.nih.gov/dsld/s3/pdf/thumbnails/17949.jpg",
      "upc_sku": "0 33674 79320 6",
      "url": "https://dsld.od.nih.gov/label/17949",
      "user_groups": [
        {
          "code": "P0250",
          "daily_value_target_group": "Adults and children 4 or more years of age",
          "description": "Adults and Children 4 years and above"
        }
      ]
    }
  ],
  "next_offset": 20,
  "observed_at_ms": 1798476232189,
  "offset": 0,
  "page_size": 20,
  "source_url": "https://api.ods.od.nih.gov/dsld/v9/brand-products/?q=Nature%27s+Way&size=20&from=0",
  "total_count": 3498
}
```

### Response fields

| Field | Meaning |
|---|---|
| `brand` | The exact name of the brand queried in the request. |
| `total_count` | The total number of product label records associated with the specified brand. |
| `labels[].dsld_id` | The unique integer identifier assigned to the label in the DSLD database. |
| `labels[].full_name` | The full commercial name of the dietary supplement product. |
| `labels[].off_market` | A boolean indicating whether the product is no longer marketed (true) or remains actively sold (false). |
| `labels[].pdf_url` | The URL pointing to the archived PDF document of the supplement facts label. |
| `labels[].upc_sku` | The barcode UPC or SKU string printed on the product packaging. |
| `labels[].ingredients[].name` | The specific chemical or botanical name of an ingredient listed on the product label. |
| `labels[].physical_state.description` | The dosage form of the supplement, such as Capsule, Tablet, or Liquid. |
| `next_offset` | The zero-based integer index to pass into subsequent requests to retrieve the next page of results. |

### Notes

- The `brand` parameter must match the exact spelling used in the database; discover valid names using [dsld-od-nih/browse-brands](browse-brands.md) or [dsld-od-nih/search-labels](search-labels.md).
- Pagination is controlled using `offset` and `page_size` (accepting between 1 and 50 items per request), with `next_offset` supplied for subsequent requests.
- Unknown brand names will result in a not_found error response rather than an empty list.
- Data comes from NIH Dietary Supplement Label Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dsld-od-nih/brand-products.json`](../../../catalog/models/dsld-od-nih/brand-products.json) · Store page: https://www.sandbase.ai/model/dsld-od-nih/brand-products
