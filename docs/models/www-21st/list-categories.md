# 21st.dev UI Component Registry List Categories API: pricing, parameters and code examples

`www-21st/list-categories` · data API · 21st.dev UI Component Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/21st-dev-ui-component-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=www-21st%2Flist-categories#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Use to discover valid category slugs for search_components.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=www-21st%2Flist-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=www-21st%2Flist-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "www-21st/list-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('www-21st/list-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("www-21st/list-categories", {});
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
	result, err := c.Run(ctx, "www-21st/list-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/www-21st/list-categories` with the body above minus `model`.

## Details

This endpoint returns all UI component categories available in the 21st.dev registry. It provides category names, slugs, and direct links, requiring no input parameters or request body.

### Use cases

- Discover valid category slugs to use when filtering components with the search endpoint.
- Populate category navigation menus or filter lists in a developer component browser.
- Map UI categories to their corresponding live web overview pages on 21st.dev.
- Monitor the full list of available component groupings across the registry.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/www-21st/list-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "name": "Buttons1,872",
      "slug": "button",
      "url": "https://21st.dev/community/components/s/button"
    }
  ],
  "total": 79
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories` | List of all component category objects available in the registry. |
| `categories[].name` | Display name of the category, concatenated with the total component count. |
| `categories[].slug` | URL-friendly string identifier for the category, used as an input filter for search queries. |
| `categories[].url` | Full HTTPS web URL pointing to the category listing page on 21st.dev. |
| `total` | Total count of categories returned in the response as an integer. |

### Notes

- This endpoint does not support pagination parameters and returns all categories in a single response.
- Use values from categories[].slug as category filters in [www-21st/search-components](search-components.md).
- Category display names in categories[].name append the numeric component count directly to the label string without delimiter spacing.
- Data comes from 21st.dev UI Component Registry and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/www-21st/list-categories.json`](../../../catalog/models/www-21st/list-categories.json) · Store page: https://www.sandbase.ai/model/www-21st/list-categories
