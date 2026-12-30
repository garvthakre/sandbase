# Unity Engine Docs, Releases & Packages List Doc Products API: pricing, parameters and code examples

`unity/list-doc-products` · data API · Unity Engine Docs, Releases & Packages · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/unity-engine-docs-releases-packages.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=unity%2Flist-doc-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List Unity documentation products, descriptions, and LLM index URLs. Filter documentation catalog entries by search query and set record limits.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=unity%2Flist-doc-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=unity%2Flist-doc-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "unity/list-doc-products"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('unity/list-doc-products', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("unity/list-doc-products", {});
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
	result, err := c.Run(ctx, "unity/list-doc-products", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/unity/list-doc-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum products to return (default 50, max 200).  |
| `query` | string |  | Optional case-insensitive filter on product title, slug, or description.  |

## Details

This API returns a list of official Unity documentation products alongside their titles, descriptions, and machine-readable LLM index URLs. It accepts an optional search query to filter products by keyword and an optional limit to control the number of returned records.

### Use cases

- Discovering the exact documentation slug for a specific Unity service or tool.
- Fetching the llms.txt URL for a product to ingest structured documentation into an AI retrieval pipeline.
- Searching across Unity's documentation catalog by keyword or topic.
- Finding valid product slugs to query detailed topic files in [unity/get-doc-index](get-doc-index.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/unity/list-doc-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum products to return (default 50, max 200). |
| `query` | string | No | Optional case-insensitive filter on product title, slug, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": "Integrate Unity Ads into your Android app by referring to the SDK integration guide and the privacy guides.",
      "llms_url": "https://docs.unity.com/en-us/ads-android/llms.txt",
      "slug": "ads-android",
      "title": "Unity Ads Android Monetization"
    }
  ],
  "source_url": "https://docs.unity.com/llms.txt"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of Unity documentation product records matching the request criteria. |
| `items[].description` | Text description outlining what the documentation product covers. |
| `items[].llms_url` | Full URL pointing to the product's dedicated llms.txt documentation index. |
| `items[].slug` | Unique URL-friendly identifier string for the product, such as 'ads-unity'. |
| `items[].title` | Official display name of the Unity documentation product. |
| `source_url` | URL of the upstream root index file from which the product list was parsed. |

### Notes

- The `limit` parameter accepts an integer between 1 and 200, defaulting to 50 if omitted.
- The `query` parameter applies a case-insensitive match against the product title, slug, and description.
- Product slugs obtained from this endpoint can be passed directly to [unity/get-doc-index](get-doc-index.md) to retrieve individual document paths.
- Data comes from Unity Engine Docs, Releases & Packages and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/unity/list-doc-products.json`](../../../catalog/models/unity/list-doc-products.json) · Store page: https://www.sandbase.ai/model/unity/list-doc-products
