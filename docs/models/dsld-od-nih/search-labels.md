# NIH Dietary Supplement Label Database Search Labels API: pricing, parameters and code examples

`dsld-od-nih/search-labels` · data API · NIH Dietary Supplement Label Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nih-dietary-supplement-label-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dsld-od-nih%2Fsearch-labels#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search NIH dietary supplement labels by text query, brand, or ingredient name. Get product summaries, ingredient lists, claims, and packaging PDF links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fsearch-labels#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dsld-od-nih%2Fsearch-labels#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dsld-od-nih/search-labels"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dsld-od-nih/search-labels', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dsld-od-nih/search-labels", {});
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
	result, err := c.Run(ctx, "dsld-od-nih/search-labels", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dsld-od-nih/search-labels` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | `relevance` (default for a term query), `newest` (default for `*`), `oldest`, `name_asc`, `name_desc`  |
| `brand` | string |  | Exact brand name filter (DSLD `brand`)  |
| `query` | string |  | Search terms; `*` matches every label (default). Elasticsearch simple query syntax: quote a phrase or UPC.  |
| `offset` | number |  | Zero-based offset of the first hit; pass `next_offset` from the previous page  |
| `status` | string |  | Market status: `all` (DSLD status=2, default), `on_market` (status=1) or `off_market` (status=0)  |
| `page_size` | number |  | Hits per page (1-100)  |
| `claim_type` | array |  | LanguaL codes; see `summary` for the code lists  |
| `label_claim` | string |  | Free-text label claim filter (DSLD `label_claim`)  |
| `product_name` | string |  | Product name filter (DSLD `product_name`)  |
| `product_type` | array |  | LanguaL codes; see `summary` for the code lists  |
| `target_group` | array |  | LanguaL codes; see `summary` for the code lists  |
| `apply_synonyms` | boolean |  | Expand ingredient terms with DSLD ingredient-group synonyms (default true)  |
| `entry_year_end` | number |  | Latest DSLD entry year, inclusive  |
| `ingredient_name` | string |  | Ingredient name filter (DSLD `ingredient_name`); matches ingredient group synonyms when `apply_synonyms` is true  |
| `supplement_form` | array |  | LanguaL codes; see `summary` for the code lists  |
| `entry_year_start` | number |  | Earliest DSLD entry year, inclusive  |
| `ingredient_category` | string |  | Ingredient category filter, e.g. `vitamin`, `botanical`  |

## Details

This API performs full-text search across the NIH Dietary Supplement Label Database (DSLD) and returns label summaries matching specified filters. Requests accept parameters such as free-text query, brand, ingredient name, market status, and LanguaL taxonomy codes. Each result includes product names, brand information, ingredient lists, label claims, and links to label PDFs and images.

### Use cases

- Search for dietary supplement products containing a specific ingredient like ubiquinol or curcuminoids.
- Look up supplement records by exact UPC barcode using a quoted search phrase.
- Filter active and discontinued supplements produced by a specific brand name.
- Retrieve label image thumbnails and original PDF files for product packaging analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dsld-od-nih/search-labels" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `apply_synonyms` | boolean | No | Expand ingredient terms with DSLD ingredient-group synonyms (default true) |
| `brand` | string | No | Exact brand name filter (DSLD `brand`) |
| `claim_type` | array<string> | No | LanguaL codes; see `summary` for the code lists |
| `entry_year_end` | number | No | Latest DSLD entry year, inclusive |
| `entry_year_start` | number | No | Earliest DSLD entry year, inclusive |
| `ingredient_category` | string | No | Ingredient category filter, e.g. `vitamin`, `botanical` |
| `ingredient_name` | string | No | Ingredient name filter (DSLD `ingredient_name`); matches ingredient group synonyms when `apply_synonyms` is true |
| `label_claim` | string | No | Free-text label claim filter (DSLD `label_claim`) |
| `offset` | number | No | Zero-based offset of the first hit; pass `next_offset` from the previous page |
| `page_size` | number | No | Hits per page (1-100) |
| `product_name` | string | No | Product name filter (DSLD `product_name`) |
| `product_type` | array<string> | No | LanguaL codes; see `summary` for the code lists |
| `query` | string | No | Search terms; `*` matches every label (default). Elasticsearch simple query syntax: quote a phrase or UPC. |
| `sort` | string | No | `relevance` (default for a term query), `newest` (default for `*`), `oldest`, `name_asc`, `name_desc` |
| `status` | string | No | Market status: `all` (DSLD status=2, default), `on_market` (status=1) or `off_market` (status=0) |
| `supplement_form` | array<string> | No | LanguaL codes; see `summary` for the code lists |
| `target_group` | array<string> | No | LanguaL codes; see `summary` for the code lists |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "labels": [
    {
      "brand_name": "AIDEVI",
      "claims": [
        {
          "code": "P0265",
          "description": "Structure/Function"
        }
      ],
      "dsld_id": 450008,
      "entry_date": "2026-11-02",
      "events": [
        {
          "date": "2026-11-02",
          "type": "Date entered into DSLD"
        }
      ],
      "full_name": "UBIQUINOL 210MG",
      "ingredients": [
        {
          "category": "other",
          "ingredient_group": null,
          "ingredient_id": null,
          "name": "Calories",
          "notes": null,
          "unii_code": null
        }
      ],
      "net_contents": [
        {
          "display": "60 Capsule(s)",
          "order": 1,
          "quantity": 60,
          "unit": "Capsule(s)"
        }
      ],
      "off_market": false,
      "pdf_url": "https://api.ods.od.nih.gov/dsld/s3/pdf/450008.pdf",
      "physical_state": {
        "code": "E0159",
        "description": "Capsule"
      },
      "product_type": {
        "code": "A1309",
        "description": "Non-Nutrient/Non-Botanical"
      },
      "thumbnail_url": "https://api.ods.od.nih.gov/dsld/s3/pdf/thumbnails/450008.jpg",
      "upc_sku": null,
      "url": "https://dsld.od.nih.gov/label/450008",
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
  "observed_at_ms": 1798476235994,
  "offset": 0,
  "page_size": 20,
  "query": "*",
  "sort": "newest",
  "source_url": "https://api.ods.od.nih.gov/dsld/v9/search-filter?q=*&sort_by=entryDate&sort_order=desc&status=2&apply_synonyms=yes&size=20&from=0",
  "status": "all",
  "total_count": 214790
}
```

### Response fields

| Field | Meaning |
|---|---|
| `labels[].dsld_id` | Unique integer identifier for the supplement label record in DSLD. |
| `labels[].full_name` | Full brand-assigned product name as listed on the supplement packaging. |
| `labels[].brand_name` | Brand name of the dietary supplement manufacturer or distributor. |
| `labels[].off_market` | Boolean flag indicating whether the product is no longer commercially available. |
| `labels[].ingredients[].name` | Common or branded chemical, botanical, or nutrient name of an ingredient. |
| `labels[].net_contents[].display` | Formatted string representing package quantity and serving unit, such as '60 Capsule(s)'. |
| `labels[].pdf_url` | Direct HTTPS URL to the full PDF copy of the supplement label. |
| `labels[].physical_state.description` | Standardized supplement delivery form, such as 'Capsule' or 'Tablet'. |
| `total_count` | Total number of supplement labels matching the query criteria across all pages. |
| `next_offset` | Zero-based offset value to pass into the next request to fetch the subsequent page of results. |

### Notes

- Paginate through results by passing the returned `next_offset` value into the `offset` parameter of your next request, using a `page_size` between 1 and 100.
- To look up products by UPC barcode, pass the formatted code enclosed in quotation marks inside the `query` parameter (e.g., `"0 15794 08124 1"`).
- Filter parameters such as `claim_type`, `product_type`, `supplement_form`, and `target_group` require LanguaL codes; retrieve valid codes using [dsld-od-nih/summary](summary.md).
- Ingredient amounts and daily value percentages are not included in these search summaries; pass `dsld_id` to [dsld-od-nih/label](label.md) to access complete nutrition panels.
- Data comes from NIH Dietary Supplement Label Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dsld-od-nih/search-labels.json`](../../../catalog/models/dsld-od-nih/search-labels.json) · Store page: https://www.sandbase.ai/model/dsld-od-nih/search-labels
