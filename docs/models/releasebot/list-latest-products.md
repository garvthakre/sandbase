# Releasebot Software Release Notes List Latest Products API: pricing, parameters and code examples

`releasebot/list-latest-products` · data API · Releasebot Software Release Notes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/releasebot-software-release-notes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=releasebot%2Flist-latest-products#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring newly tracked or recently updated developer tools and SaaS products on Releasebot.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=releasebot%2Flist-latest-products#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=releasebot%2Flist-latest-products#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "releasebot/list-latest-products"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('releasebot/list-latest-products', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("releasebot/list-latest-products", {});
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
	result, err := c.Run(ctx, "releasebot/list-latest-products", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/releasebot/list-latest-products` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of products to return (default 24).  |
| `offset` | number |  | Pagination offset (default 0).  |

## Details

This API retrieves a paginated list of recently tracked or updated software products and tools from Releasebot. It accepts optional pagination controls to limit the number of returned entries and navigate through results. Each entry includes product metadata, vendor identifiers, and direct links to release changelogs.

### Use cases

- Monitor newly added developer tools and SaaS platforms across the software ecosystem.
- Track updates to specific product changelog sources and feeds over time.
- Display recent software releases inside an internal developer dashboard or feed reader.
- Discover vendor identifiers to query with the [releasebot/get-vendor-releases](get-vendor-releases.md) endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/releasebot/list-latest-products" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of products to return (default 24). |
| `offset` | number | No | Pagination offset (default 0). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "created_at": "2026-12-24T19:19:48.093274+00:00",
      "name": "GoValue",
      "slug": "govalue",
      "source_url": "https://govalue.on.deploybase.dev/feed.xml",
      "url": "https://releasebot.io/updates/govalue",
      "vendor_name": "GoValue",
      "vendor_slug": "govalue"
    }
  ],
  "next_offset": 24,
  "offset": 0,
  "returned": 22,
  "url": "https://releasebot.io/updates/latest"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | Array of software product records recently added or updated on the platform. |
| `items[].created_at` | The ISO 8601 timestamp indicating when the product was first recorded. |
| `items[].name` | The human-readable display name of the software product. |
| `items[].slug` | The unique URL-safe identifier for the product. |
| `items[].source_url` | The direct URL to the external release feed, changelog page, or repository atom feed. |
| `items[].url` | The canonical URL to the product's release update page on Releasebot. |
| `items[].vendor_name` | The display name of the organization or developer responsible for the product. |
| `items[].vendor_slug` | The URL-safe slug identifying the product's vendor. |
| `next_offset` | The offset integer to provide in the next request to retrieve the subsequent page of products. |
| `returned` | The integer count of product records returned in the current response. |

### Notes

- Pagination uses offset and limit parameters, with a default limit of 24 items per request.
- Pass the value from `next_offset` into the `offset` parameter of your next request to iterate through the complete catalog.
- Use the returned `vendor_slug` with [releasebot/get-vendor-releases](get-vendor-releases.md) to inspect all releases for a specific publisher.
- Data comes from Releasebot Software Release Notes and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/releasebot/list-latest-products.json`](../../../catalog/models/releasebot/list-latest-products.json) · Store page: https://www.sandbase.ai/model/releasebot/list-latest-products
