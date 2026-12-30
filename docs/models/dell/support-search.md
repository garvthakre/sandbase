# Dell Support Search API: pricing, parameters and code examples

`dell/support-search` · data API · Dell · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dell.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dell%2Fsupport-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Turn a model number or product name (PB16250, XPS 13 9310, Latitude 5550) into a support product code such as dell-pro-pb16250-laptop.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dell%2Fsupport-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dell%2Fsupport-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dell/support-search", "query": "PB16250"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dell/support-search', {'query': 'PB16250'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dell/support-search", {
  "query": "PB16250"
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
	result, err := c.Run(ctx, "dell/support-search", sandbase.Params{
		"query": "PB16250",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dell/support-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string | yes | Words that must all appear in the product name or support code (case-insensitive).  |
| `locale` | string |  | Support locale; the catalog language and country follow from it. Pattern: ^[a-z]{2}-[a-z]{2}$.  |

## Details

The Dell Support Search API searches Dell's support product catalog by model number or product name fragment. It returns matching product names, official support URLs, and support product codes based on a search query, optional locale, and result limit.

### Use cases

- Convert user-entered model numbers like 'PB16250' into canonical support product codes.
- Look up the official Dell support documentation URL for a specific device.
- Retrieve product identifiers needed to fetch manuals via the [dell/manual-chapter](manual-chapter.md) API.
- Acquire key identifiers for retrieving troubleshooting and driver files through the [dell/support-documents](support-documents.md) API.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dell/support-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "PB16250"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `locale` | string | No | Support locale; the catalog language and country follow from it. Pattern: ^[a-z]{2}-[a-z]{2}$. |
| `query` | string | Yes | Words that must all appear in the product name or support code (case-insensitive). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_size": 6141,
  "count": 1,
  "locale": "en-us",
  "observed_at_ms": 1798474360763,
  "products": [
    {
      "product_name": "Dell Pro 16 Plus PB16250",
      "support_product_code": "dell-pro-pb16250-laptop",
      "support_url": "https://www.dell.com/support/product-details/en-us/product/dell-pro-pb16250-laptop/overview"
    }
  ],
  "query": "PB16250",
  "total_matches": 1,
  "url": "https://www.dell.com/support/productsmfe/en-us/api/catalog/autosuggest?language=en&country=us"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `catalog_size` | Total number of products indexed in the specified locale's catalog. |
| `count` | Number of product items returned in the current response. |
| `locale` | Support locale used for the search, formatted as language and country codes (e.g., 'en-us'). |
| `observed_at_ms` | Timestamp when the catalog lookup was performed, represented in Unix milliseconds. |
| `products[].product_name` | Full marketing name of the matched Dell device. |
| `products[].support_product_code` | Canonical hyphenated identifier used by Dell support APIs to query device documentation and manuals. |
| `products[].support_url` | Full web URL to the product's overview page on Dell Support. |
| `query` | Search string matched against product names and support codes. |
| `total_matches` | Total number of catalog items that match the provided query words. |
| `url` | Direct URL of the upstream catalog endpoint queried for the request. |

### Notes

- The query parameter requires all specified words to appear in the product name or support code (case-insensitive).
- If no products match the query, the response returns an empty products array with total_matches set to 0.
- The returned support_product_code serves as the required input key for [dell/support-documents](support-documents.md) and [dell/manual-chapter](manual-chapter.md).
- The locale parameter must follow the regular expression pattern '^[a-z]{2}-[a-z]{2}$'.
- Data comes from Dell and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dell/support-search.json`](../../../catalog/models/dell/support-search.json) · Store page: https://www.sandbase.ai/model/dell/support-search
