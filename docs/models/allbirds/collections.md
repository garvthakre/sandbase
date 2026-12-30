# Allbirds Collections API: pricing, parameters and code examples

`allbirds/collections` · data API · Allbirds · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/allbirds.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=allbirds%2Fcollections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List curated collection links from the Allbirds US homepage.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=allbirds%2Fcollections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=allbirds%2Fcollections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "allbirds/collections"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('allbirds/collections', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("allbirds/collections", {});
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
	result, err := c.Run(ctx, "allbirds/collections", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/allbirds/collections` with the body above minus `model`.

## Details

This API returns curated collection links extracted from the Allbirds US homepage, including collection titles, handles, and destination URLs. It requires no request parameters. It provides partial discovery of currently featured collections rather than a full archive of all past collections.

### Use cases

- Discover featured category handles and navigation links currently shown on the US storefront.
- Feed active collection URLs into downstream data pipelines for catalog auditing.
- Monitor changes to promotional and seasonal collection banners over time.
- Collect starting URLs for product discovery workflows across core shopping categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/allbirds/collections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "complete": false,
  "next_page": null,
  "observed_at_ms": 1798474433209,
  "records": [
    {
      "handle": "bfcm-mens",
      "name": "Shop Men",
      "url": "https://www.allbirds.com/collections/bfcm-mens"
    }
  ],
  "source_url": "https://www.allbirds.com/",
  "warnings": [
    "US storefront only. Discovery omits unlabelled prices; product offers retain explicit source currency. Tax and shipping basis are unknown. Stock is a source ..."
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `complete` | Boolean flag indicating whether the collection list is complete or partial. |
| `next_page` | Pagination token or URL for the next page of collections, or null if no additional pages exist. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the storefront homepage was inspected. |
| `records[]` | Array of collection objects detected on the homepage. |
| `records[].handle` | Collection path slug used in the store's URL hierarchy. |
| `records[].name` | Anchor text or label associated with the collection link. |
| `records[].url` | Full web URL to the collection listing page. |
| `source_url` | URL of the storefront page where the collections were observed. |
| `warnings[]` | List of informational notices detailing storefront limitations, currency handling, and catalog boundaries. |

### Notes

- Requests require an empty JSON body with no input parameters.
- Results reflect only links displayed on the US homepage and do not include the full historical catalog of collections.
- For product-level data discovered from these collections, query [allbirds/product](product.md) or [allbirds/details](details.md).
- Data comes from Allbirds and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/allbirds/collections.json`](../../../catalog/models/allbirds/collections.json) · Store page: https://www.sandbase.ai/model/allbirds/collections
