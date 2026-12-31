# Kijiji Canada Category Details API: pricing, parameters and code examples

`kijiji-ca/get-category` · data API · Kijiji Canada · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/kijiji-canada.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=kijiji-ca%2Fget-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before filtering by make, body type or similar, or to map canonical values in results to labels.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Fget-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=kijiji-ca%2Fget-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "kijiji-ca/get-category", "category_id": 10}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('kijiji-ca/get-category', {'category_id': 10})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("kijiji-ca/get-category", {
  "category_id": 10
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
	result, err := c.Run(ctx, "kijiji-ca/get-category", sandbase.Params{
		"category_id": 10,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/kijiji-ca/get-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `category_id` | number | yes | Kijiji category id, e.g. 174 = Cars & Trucks.  |

## Details

This API returns details for a specific Kijiji Canada category, including its hierarchical path and allowable filter attributes. It accepts a numeric category identifier as input and outputs the canonical filter values used by search endpoints.

### Use cases

- Look up canonical filter codes to build queries for [kijiji-ca/search-listings](search-listings.md).
- Map encoded attribute values from listing results to human-readable display labels.
- Construct category breadcrumb navigation using the hierarchy path.
- Populate dynamic filter options and dropdowns based on category-specific attributes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/kijiji-ca/get-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_id": 10}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | number | Yes | Kijiji category id, e.g. 174 = Cars & Trucks. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribute_count": 1,
  "attributes": [
    {
      "id": "328",
      "name": "forsaleby",
      "values": [
        {
          "label": "Owner",
          "seo_slug": null,
          "value": "ownr"
        }
      ]
    }
  ],
  "country": "CA",
  "id": 10,
  "name": "Buy & Sell",
  "observed_at_ms": 1798476044359,
  "parent_id": 0,
  "path": [
    {
      "id": 10,
      "name": "Buy & Sell"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier of the requested category. |
| `name` | Display name of the category. |
| `parent_id` | Numeric identifier of the parent category, or 0 if it is a top-level category. |
| `country` | Two-letter ISO country code, such as CA. |
| `path[].id` | Numeric identifier for a category level within the hierarchical breadcrumb path. |
| `path[].name` | Display name for a category level within the hierarchical breadcrumb path. |
| `attributes[].name` | Filter attribute key name, such as forsaleby or transmission. |
| `attributes[].values[].label` | Human-readable label for an attribute option. |
| `attributes[].values[].value` | Canonical code string accepted by search filters for this attribute option. |
| `observed_at_ms` | Timestamp representing when this category configuration was captured, in Unix epoch milliseconds. |

### Notes

- Requires a valid numeric `category_id`, such as 10 for Buy & Sell.
- Use the values in `attributes[].values[].value` to set filter parameters in [kijiji-ca/search-listings](search-listings.md).
- The `path` array contains hierarchy levels sorted from top-level parent down to the target category.
- Data comes from Kijiji Canada and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/kijiji-ca/get-category.json`](../../../catalog/models/kijiji-ca/get-category.json) · Store page: https://www.sandbase.ai/model/kijiji-ca/get-category
