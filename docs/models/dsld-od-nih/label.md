# NIH Dietary Supplement Label Database Label API: pricing, parameters and code examples

`dsld-od-nih/label` · data API · NIH Dietary Supplement Label Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-dietary-supplement-label-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dsld-od-nih%2Flabel#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have a `dsld_id` (from search_labels, brand_products or browse_products) or a `https://dsld.od.nih.gov/label/{id}` URL and need ingredient amounts, %DV, directions or warnings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Flabel#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Flabel#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dsld-od-nih/label", "dsld_id": 323200}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dsld-od-nih/label', {'dsld_id': 323200})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dsld-od-nih/label", {
  "dsld_id": 323200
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
	result, err := c.Run(ctx, "dsld-od-nih/label", sandbase.Params{
		"dsld_id": 323200,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dsld-od-nih/label` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Label page URL, `https://dsld.od.nih.gov/label/{dsld_id}`; alternative to `dsld_id`  |
| `dsld_id` | number |  | DSLD label id  |

## Details

This API retrieves complete label information for a specific entry in the NIH Dietary Supplement Label Database (DSLD). It returns product identifiers, brand details, full Supplement Facts ingredient tables, daily values, claims, warnings, and label media files. Requests require either a numerical `dsld_id` or the direct label URL.

### Use cases

- Extract active ingredient dosages, units, and %DV for specific dietary supplement formulations.
- Verify product claims, allergen declarations, and safety warning statements printed on packaging.
- Access official packaging assets using the provided label thumbnail and PDF URLs.
- Track product packaging history and reformulations through linked label relationships.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dsld-od-nih/label" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dsld_id": 323200}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dsld_id` | number | No | DSLD label id |
| `url` | string | No | Label page URL, `https://dsld.od.nih.gov/label/{dsld_id}`; alternative to `dsld_id` |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand_ip_symbol": "®",
  "brand_name": "Oregon's Wild Harvest",
  "bundle_name": null,
  "claims": [
    {
      "code": "P0115",
      "description": "All Other"
    }
  ],
  "contacts": [
    {
      "city": "Redmond",
      "contact_id": 15182,
      "country": "USA",
      "email": null,
      "name": "Oregon's Wild Harvest",
      "phone_number": "800-316-6869",
      "state": "OR",
      "street_address": null,
      "text": "Manufactured with love by",
      "types": [
        "Manufacturer"
      ],
      "web_address": "oregonswildharvest.com",
      "zip_code": "97756"
    }
  ],
  "dsld_id": 323200,
  "entry_date": "2025-02-23",
  "events": [
    {
      "date": "2025-02-23",
      "type": "Date entered into DSLD"
    }
  ],
  "full_name": "Ashwagandha",
  "has_outer_carton": null,
  "ingredient_rows": [
    {
      "alternate_names": [],
      "category": "botanical",
      "depth": 0,
      "description": null,
      "forms": [
        {
          "category": "botanical",
          "ingredient_group": "Ashwagandha",
          "ingredient_id": 104304,
          "name": "Withania somnifera",
          "order": 1,
          "percent": null,
          "prefix": null,
          "unii_code": null
        }
      ],
      "ingredient_group": "Ashwagandha",
      "ingredient_id": 325835,
      "name": "Ashwagandha",
      "notes": "organic",
      "order": 1,
      "parent_order": null,
      "quantities": [
        {
          "daily_values": [
            {
              "footnote": "Daily Value not established",
              "operator": null,
              "percent": null,
              "target_group": "Adults and children 4 or more years of age"
            }
          ],
          "operator": "=",
          "quantity": 1200,
          "serving_size_order": 1,
          "serving_size_quantity": 3,
          "serving_size_unit": "Capsule(s)",
          "unit": "mg"
        }
      ],
      "unii_code": null
    }
  ],
  "label_relationships": [
    {
      "dsld_id": 175507,
      "type": "Image difference, same product"
    }
  ],
  "net_contents": [
    {
      "display": "90 Organic Vegan Capsule(s)",
      "order": 1,
      "quantity": 90,
      "unit": "Organic Vegan Capsule(s)"
    }
  ],
  "nhanes_id": null,
  "observed_at_ms": 1798478810556,
  "off_market": false,
  "other_ingredients": {
    "ingredients": [
      {
        "alternate_names": [],
        "category": "complex carbohydrate",
        "ingredient_group": "Pullulan",
        "ingredient_id": 346902,
        "name": "Pullulan",
        "order": 1,
        "unii_code": "8ZQ0AYU1TT"
      }
    ],
    "text": null
  },
  "pdf_file": "323200_document.pdf",
  "pdf_url": "https://api.ods.od.nih.gov/dsld/s3/pdf/323200.pdf",
  "percent_dv_footnote": "Not Present",
  "physical_state": {
    "code": "E0159",
    "description": "Capsule"
  },
  "product_type": {
    "code": "A1306",
    "description": "Botanical"
  },
  "product_version_code": "R17",
  "serving_sizes": [
    {
      "in_sfb": true,
      "max_daily_servings": 3,
      "max_quantity": 1,
      "min_daily_servings": 3,
      "min_quantity": 1,
      "notes": null,
      "order": 1,
      "unit": "Capsule(s)"
    }
  ],
  "servings_per_container": "30",
  "source_url": "https://api.ods.od.nih.gov/dsld/v9/label/323200",
  "statements": [
    {
      "notes": "Organic to our roots\nAs certified organic farmers since 1994, our regenerative practices heal the land and water and sequester carbon from the atmosphere, wh...",
      "type": "General Statements: All Other Content"
    }
  ],
  "target_groups": [
    "Adult (18 - 50 Years)"
  ],
  "thumbnail_file": "323200_thumbnail.jpg",
  "thumbnail_url": "https://api.ods.od.nih.gov/dsld/s3/pdf/thumbnails/323200.jpg",
  "upc_sku": "7 06195 00090 9",
  "url": "https://dsld.od.nih.gov/label/323200",
  "user_groups": [
    {
      "code": "P0250",
      "daily_value_target_group": "Adults and children 4 or more years of age",
      "description": "Adults and Children 4 years and above"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dsld_id` | The unique numerical identifier assigned to the label record in the DSLD. |
| `brand_name` | The primary brand or manufacturer name associated with the product. |
| `upc_sku` | The barcode UPC or manufacturer SKU string printed on the product packaging. |
| `ingredient_rows[].name` | The common or primary name of the active ingredient listed in the Supplement Facts panel. |
| `ingredient_rows[].quantities[].quantity` | The numeric quantity of the ingredient per serving, measured in the unit specified by the corresponding unit field. |
| `ingredient_rows[].quantities[].daily_values[].percent` | The percent daily value (%DV) for the targeted population, or null if no daily value is established. |
| `other_ingredients.ingredients[].name` | The name of an inactive or excipient ingredient listed outside the primary Supplement Facts panel. |
| `statements[].notes` | The transcribed text of product warnings, precautions, allergen notes, or marketing statements. |
| `serving_sizes[].unit` | The unit of measurement for a single serving, such as Capsule(s) or milliliters. |
| `pdf_url` | The full HTTPS URL pointing to the scanned PDF document of the original product label. |

### Notes

- You can find target label identifiers using endpoints like [dsld-od-nih/search-labels](search-labels.md) or [dsld-od-nih/brand-products](brand-products.md).
- Accepts either a numerical `dsld_id` or a canonical `url` string in the format `https://dsld.od.nih.gov/label/{dsld_id}`.
- Nested ingredient entries in proprietary blends or multi-level panels are represented as flat rows using `depth` and `parent_order` properties.
- Data comes from NIH Dietary Supplement Label Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dsld-od-nih/label.json`](../../../catalog/models/dsld-od-nih/label.json) · Store page: https://www.sandbase.ai/model/dsld-od-nih/label
