# Pracuj.pl Dictionary API: pricing, parameters and code examples

`pracuj-pl/dictionary` · data API · Pracuj.pl · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/pracuj-pl.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=pracuj-pl%2Fdictionary#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To resolve the ids and codes returned by `facets` or accepted by `search_offers` to their labels, or to browse the site's category tree.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=pracuj-pl%2Fdictionary#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=pracuj-pl%2Fdictionary#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "pracuj-pl/dictionary", "name": "categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('pracuj-pl/dictionary', {'name': 'categories'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("pracuj-pl/dictionary", {
  "name": "categories"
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
	result, err := c.Run(ctx, "pracuj-pl/dictionary", sandbase.Params{
		"name": "categories",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/pracuj-pl/dictionary` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string | yes | Name.  |
| `language` | string |  | Language.  |

## Details

This API returns reference dictionaries for Pracuj.pl search filters, including hierarchical job categories, position levels, and work modes. It accepts a dictionary name and an optional language parameter to return localized labels in Polish or English. Use this endpoint to map raw filter identifiers to human-readable names.

### Use cases

- Translate category IDs and work mode codes returned by pracuj-pl/facets into readable labels.
- Populate dropdown menus and category selectors with valid search filter IDs for pracuj-pl/search-offers.
- Build a category tree navigation structure using parent-child relationship codes.
- Retrieve localized job seniority names and IT short names in Polish or English.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/pracuj-pl/dictionary" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"name": "categories"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Language. |
| `name` | string | Yes | Name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "PL",
  "items": [
    {
      "adjacent_codes": [],
      "code": "5001",
      "group": null,
      "id": 5001,
      "it_name": null,
      "level": 1,
      "name": "Administracja biurowa",
      "parent_code": null,
      "short_name": null
    }
  ],
  "language": "pl",
  "name": "categories",
  "observed_at_ms": 1798437211539
}
```

### Response fields

| Field | Meaning |
|---|---|
| `country` | Two-letter ISO country code associated with the dictionary data. |
| `language` | Language code of the returned item labels, such as "pl". |
| `name` | Identifier of the requested dictionary, such as "categories". |
| `observed_at_ms` | Unix timestamp in milliseconds when the dictionary data was recorded. |
| `items[].id` | Unique integer identifier for the entry, passed to search endpoints as filter IDs. |
| `items[].code` | String code identifying the dictionary entry. |
| `items[].level` | Depth level in the hierarchy, where 1 indicates a root category and 2 indicates a subcategory. |
| `items[].name` | Localized display label for the dictionary item. |
| `items[].parent_code` | The code of the parent category for subcategories, or null for root-level entries. |

### Notes

- Dictionary identifiers and codes map directly to input parameters used in [pracuj-pl/search-offers](search-offers.md).
- Hierarchical dictionaries such as categories contain two levels, linked via `level` and `parent_code`.
- To decode aggregations, pass the key names returned by [pracuj-pl/facets](facets.md) into the `name` parameter.
- Data comes from Pracuj.pl and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/pracuj-pl/dictionary.json`](../../../catalog/models/pracuj-pl/dictionary.json) · Store page: https://www.sandbase.ai/model/pracuj-pl/dictionary
