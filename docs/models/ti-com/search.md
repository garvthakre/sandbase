# Texas Instruments Catalog Search API: pricing, parameters and code examples

`ti-com/search` · data API · Texas Instruments · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/texas-instruments.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ti-com%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find TI parts for a function or spec ("buck converter 5V 3A", "I2C level shifter"), resolve a partial part number, or find app notes and datasheets on a topic.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ti-com%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ti-com%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ti-com/search", "query": "LM358"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ti-com/search', {'query': 'LM358'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ti-com/search", {
  "query": "LM358"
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
	result, err := c.Run(ctx, "ti-com/search", sandbase.Params{
		"query": "LM358",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ti-com/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `type` | string |  | product = product folders (generic part numbers), part = orderable part numbers, document = technical documents.  |
| `limit` | number |  | Limit.  |
| `query` | string | yes | Keywords or a part number.  |
| `offset` | number |  | Offset.  |

## Details

This API searches the ti.com site index for products, orderable part numbers, and technical documentation. It accepts a text search query, an optional result type filter, and pagination parameters to return matching records with lifecycle statuses, product families, and URLs.

### Use cases

- Find TI product families that match generic functional descriptions such as 'buck converter 5V 3A'.
- Resolve partial or base part numbers into generic product folders and related orderable variants.
- Search for application notes, user guides, and technical literature by keyword or literature number.
- Look up the current lifecycle status and category taxonomy for a specific component.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ti-com/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "LM358"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `query` | string | Yes | Keywords or a part number. |
| `type` | string | No | product = product folders (generic part numbers), part = orderable part numbers, document = technical documents. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "limit": 10,
  "next_offset": 10,
  "observed_at_ms": 1798474416129,
  "offset": 0,
  "query": "LM358",
  "results": [
    {
      "date": "2026-12-28",
      "description": "TI’s LM358 is a Dual, 30-V, 700-kHz operational amplifier. Find parameters, ordering and quality information",
      "document_type": null,
      "family_path": [
        "Amplifiers"
      ],
      "file_type": "html",
      "literature_number": null,
      "part_number": "LM358",
      "related_part_numbers": [
        "LM358APE4"
      ],
      "status": "ACTIVE",
      "title": "LM358",
      "type": "product",
      "url": "https://www.ti.com/product/LM358"
    }
  ],
  "total": 53,
  "type": "product"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of search results matching the query across the index. |
| `next_offset` | Integer offset value to supply in the next request to fetch the subsequent page of results. |
| `results[].part_number` | Generic base part number or orderable part number identifier. |
| `results[].status` | Current product lifecycle status, such as ACTIVE. |
| `results[].family_path[]` | Product category hierarchy on ti.com, ordered from broadest category down to the specific product family. |
| `results[].related_part_numbers[]` | List of specific orderable part numbers or variants associated with the product folder. |
| `results[].description` | Summary of the component's primary electrical specifications, features, and intended use. |
| `results[].url` | Direct URL to the product folder, orderable part page, or document on ti.com. |

### Notes

- Set the `type` parameter to `product` for base product folders, `part` for orderable part numbers, or `document` for technical literature.
- Pagination is controlled via `limit` and `offset`, where an offset equal to or greater than `total` returns an empty `results` array.
- After locating a target part or document, fetch full technical details using [ti-com/product](product.md) or retrieve PDFs using [ti-com/datasheet](datasheet.md).
- Data comes from Texas Instruments and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ti-com/search.json`](../../../catalog/models/ti-com/search.json) · Store page: https://www.sandbase.ai/model/ti-com/search
