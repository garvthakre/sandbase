# Allbirds Details API: pricing, parameters and code examples

`allbirds/details` · data API · Allbirds · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/allbirds.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=allbirds%2Fdetails#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read substantive product design, materials, sustainability and care sections.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=allbirds%2Fdetails#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=allbirds%2Fdetails#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "allbirds/details", "url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('allbirds/details', {'url': 'https://www.allbirds.com/products/mens-dasher-nz-blizzard'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("allbirds/details", {
  "url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard"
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
	result, err := c.Run(ctx, "allbirds/details", sandbase.Params{
		"url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/allbirds/details` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Pattern: ^https://www\.allbirds\.com/products/[a-z0-9-]+$.  |

## Details

The Allbirds Details API extracts unstructured product content including design context, material breakdowns, and care instructions from an Allbirds product page. It requires a valid Allbirds product URL adhering to the standard product path pattern.

### Use cases

- Extracting material composition and fiber sources for sustainability compliance reporting.
- Displaying footwear cleaning and care directions within resale or post-purchase applications.
- Analyzing design intent and product descriptions across footwear lines for competitive research.
- Enriching internal catalog listings with official product specifications and fabric descriptions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/allbirds/details" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Pattern: ^https://www\.allbirds\.com/products/[a-z0-9-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": true,
  "next_page": null,
  "observed_at_ms": 1798477527321,
  "records": [
    {
      "section": "whyWeMadeThis",
      "text": "A new take on our fan-favorite Dasher, made for busy days and spontaneous plans. Lightweight, breathable comfort keeps you cool as you move, with added heel ..."
    }
  ],
  "source_url": "https://www.allbirds.com/products/mens-dasher-nz-blizzard",
  "warnings": [
    "US storefront only. Discovery omits unlabelled prices; product offers retain explicit source currency. Tax and shipping basis are unknown. Stock is a source ..."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `complete` | Boolean flag indicating whether the content extraction process completed. |
| `next_page` | Pagination cursor for subsequent records, or null when all data is present. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds marking when the page content was retrieved. |
| `records[]` | List of extracted content sections from the product page. |
| `records[].section` | Label identifying the topic of the extracted text, such as whyWeMadeThis, materials, or care. |
| `records[].text` | Extracted text content for the corresponding section. |
| `source_url` | The exact product page URL that was processed. |
| `warnings[]` | Informational notices or parsing limitations relevant to the retrieved data. |

### Notes

- The input url must match the regex pattern ^https://www\.allbirds\.com/products/[a-z0-9-]+$.
- Pages with unsupported layouts fail closed and return empty record lists rather than partial extractions.
- To obtain structured pricing, sizes, and colorway availability, use [allbirds/product](product.md) or [allbirds/variants](variants.md).
- Data comes from Allbirds and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/allbirds/details.json`](../../../catalog/models/allbirds/details.json) · Store page: https://www.sandbase.ai/model/allbirds/details
