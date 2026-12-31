# GetApp Category Software Listings API: pricing, parameters and code examples

`getapp/list-software-by-category` · data API · GetApp · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/getapp.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=getapp%2Flist-software-by-category#inspect)

**Price:** $0.01 per call · **Modes:** async

List software products in a specific category with pagination. Returns listings with ratings, reviews, pricing info, and facets for filtering.

## Pricing

- **$0.01 per call** (USD)

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=getapp%2Flist-software-by-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=getapp%2Flist-software-by-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: async (default `async`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "getapp/list-software-by-category", "category_slug": "customer-management-software/crm"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('getapp/list-software-by-category', {'category_slug': 'customer-management-software/crm'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("getapp/list-software-by-category", {
  "category_slug": "customer-management-software/crm"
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
	result, err := c.Run(ctx, "getapp/list-software-by-category", sandbase.Params{
		"category_slug": "customer-management-software/crm",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

With plain HTTP, async runs return `{"id", "status": "pending"}`. Poll until `completed` or `failed`:

```bash
curl https://api.sandbase.ai/v1/run/$RUN_ID -H "Authorization: Bearer $SANDBASE_API_KEY"
```

Same call via the path form: `POST /v1/api/getapp/list-software-by-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | integer |  | Page number for pagination (1-based). range -9007199254740991–9007199254740991 |
| `category_slug` | string | yes | Category URL path segment from list_categories cta_urls.detail, without leading/trailing slashes (e.g. 'customer-management-software/crm', 'collaboration-software/project-management').  |

## Details

List software products in a specific category with pagination. Returns listings with ratings, reviews, pricing info, and facets for filtering.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/getapp/list-software-by-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category_slug": "customer-management-software/crm", "page": 1}'
```

This API runs asynchronously. The call returns a task `id` with status `pending`; poll `GET https://api.sandbase.ai/v1/run/{id}` until `status` is `completed` and read the result from `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_slug` | string | Yes | Category URL path segment from list_categories cta_urls.detail, without leading/trailing slashes (e.g. 'customer-management-software/crm', 'collaboration-software/project-management'). |
| `page` | integer | No | Page number for pagination (1-based). |

### Pricing

Flat price per call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/getapp/list-software-by-category.json`](../../../catalog/models/getapp/list-software-by-category.json) · Store page: https://www.sandbase.ai/model/getapp/list-software-by-category
