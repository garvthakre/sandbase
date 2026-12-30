# Printify POD Product & List Print Providers API: pricing, parameters and code examples

`printify/list-print-providers` · data API · Printify POD Product & · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/printify-pod-product.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=printify%2Flist-print-providers#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Printify print provider IDs, slugs, names, and profile URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=printify%2Flist-print-providers#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=printify%2Flist-print-providers#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "printify/list-print-providers"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('printify/list-print-providers', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("printify/list-print-providers", {});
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
	result, err := c.Run(ctx, "printify/list-print-providers", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/printify/list-print-providers` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum providers to return (default 50).  |
| `query` | string |  | Optional provider name or slug substring filter.  |

## Details

This API retrieves a list of Printify print fulfillment providers, including their IDs, display names, slugs, and profile links. It accepts optional parameters to limit the number of returned items and filter results by a name or slug substring.

### Use cases

- Mapping Printify provider IDs and slugs to products within a print-on-demand catalog.
- Searching for specific fulfillment partners using name or slug substrings.
- Generating direct links to Printify fulfillment provider profile pages.
- Maintaining an up-to-date local directory of available Printify print vendors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/printify/list-print-providers" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum providers to return (default 50). |
| `query` | string | No | Optional provider name or slug substring filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "matched": 77,
  "providers": [
    {
      "id": 104,
      "name": "Acrylic Idea Factory",
      "slug": "acrylic-idea-factory",
      "url": "https://printify.com/app/print-provider/104/acrylic-idea-factory"
    }
  ],
  "returned": 50,
  "total": 77,
  "url": "https://printify.com/sitemaps/sitemap/sitemap-print-providers.xml"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `matched` | The total number of providers that matched the search criteria. |
| `returned` | The number of provider records returned in the current response. |
| `total` | The overall count of providers available across the entire directory. |
| `url` | The URL of the source directory list. |
| `providers[]` | List of provider records matching the request. |
| `providers[].id` | Unique integer identifier for the print provider. |
| `providers[].name` | Display name of the print provider. |
| `providers[].slug` | URL-safe string identifier for the print provider. |
| `providers[].url` | Web URL to the provider's profile on Printify. |

### Notes

- The `limit` parameter defaults to 50 if not specified.
- The `query` parameter checks for substring matches against both provider names and slugs.
- Combine provider details with [printify/search-blueprints](search-blueprints.md) to locate product blueprints supported by specific print providers.
- Data comes from Printify POD Product & and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/printify/list-print-providers.json`](../../../catalog/models/printify/list-print-providers.json) · Store page: https://www.sandbase.ai/model/printify/list-print-providers
