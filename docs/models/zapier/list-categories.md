# Zapier App Integration Directory List Categories API: pricing, parameters and code examples

`zapier/list-categories` · data API · Zapier App Integration Directory · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/zapier-app-integration-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=zapier%2Flist-categories#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding valid category slugs to pass to list_apps.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=zapier%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=zapier%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "zapier/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('zapier/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("zapier/list-categories", {});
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
	result, err := c.Run(ctx, "zapier/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/zapier/list-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Optional case-insensitive filter matched against category title, slug, or description.  |

## Details

This API retrieves categories from the Zapier app directory, including each category's identifier, title, slug, and hierarchy role. It accepts an optional search query string to filter categories by matching against their title, slug, or description.

### Use cases

- Discover valid category slugs to filter apps when calling the list apps endpoint.
- Populate category navigation menus or filtering dropdowns in an integration directory.
- Search for specific integration sectors like artificial intelligence or marketing.
- Map category identifiers and hierarchy roles to internal taxonomy structures.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/zapier/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `query` | string | No | Optional case-insensitive filter matched against category title, slug, or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "description": "Contains all the services.",
      "id": 87,
      "role": "parent",
      "slug": "all",
      "title": "All",
      "url": "https://zapier.com/api/v4/app-directory/categories/all/"
    }
  ],
  "category_count": 19,
  "source_url": "https://zapier.com/api/v4/app-directory/categories/?limit=100"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories` | An array of category objects available in the app directory. |
| `categories[].id` | The unique integer identifier for the category. |
| `categories[].title` | The human-readable name of the category. |
| `categories[].slug` | The URL-safe string identifier for the category. |
| `categories[].description` | A short summary explaining what types of tools or services are grouped in the category. |
| `categories[].role` | The hierarchical position or classification level of the category, such as parent. |
| `categories[].url` | The direct API endpoint URL for retrieving details about this specific category. |
| `category_count` | The total number of category items returned in the response. |
| `source_url` | The full source API request URL used to fetch the category listing. |

### Notes

- Use category slugs retrieved from this endpoint as input parameters for [zapier/list-apps](list-apps.md).
- The optional `query` parameter performs a case-insensitive substring search across the category title, slug, and description fields.
- An empty JSON object `{}` can be passed as the request body to retrieve all standard categories.
- Data comes from Zapier App Integration Directory and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/zapier/list-categories.json`](../../../catalog/models/zapier/list-categories.json) · Store page: https://www.sandbase.ai/model/zapier/list-categories
