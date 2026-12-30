# 21st.dev UI Component Registry Search Components API: pricing, parameters and code examples

`www-21st/search-components` · data API · 21st.dev UI Component Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/21st-dev-ui-component-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=www-21st%2Fsearch-components#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Start here to discover 21st.dev UI components and obtain username/slug identifiers for get_component.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=www-21st%2Fsearch-components#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=www-21st%2Fsearch-components#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "www-21st/search-components"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('www-21st/search-components', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("www-21st/search-components", {});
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
	result, err := c.Run(ctx, "www-21st/search-components", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/www-21st/search-components` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of components to return (1-60).  |
| `query` | string |  | Optional search keyword or phrase (e.g. 'navbar', 'modal', 'dashboard', 'text animation'). Every word must match; tag matches come first.  |
| `category` | string |  | Optional category or tag slug from list_categories (e.g. 'button', 'ai-chat', 'hero'). Lists that category; with query, keeps only its components whose name, slug or author contain every query word. Unknown slugs fail…  |

## Details

This API searches and lists React and Tailwind UI components registered on 21st.dev. It accepts optional search keywords, category slugs, and a limit to filter results. Responses include component metadata such as display names, URL slugs, and author usernames.

### Use cases

- Search for UI components matching keywords like buttons, modals, or animations.
- Browse components belonging to a specific category obtained from the category list.
- Retrieve component slugs and author usernames needed to fetch source code with www-21st/get-component.
- Filter category-specific component libraries using multi-word keyword combinations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/www-21st/search-components" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional category or tag slug from list_categories (e.g. 'button', 'ai-chat', 'hero'). Lists that category; with query, keeps only its components whose name, slug or author contain every query word. Unknown slugs fail with not_found. |
| `limit` | number | No | Maximum number of components to return (1-60). |
| `query` | string | No | Optional search keyword or phrase (e.g. 'navbar', 'modal', 'dashboard', 'text animation'). Every word must match; tag matches come first. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "name": "vitra glass pricing",
      "slug": "vitra-glass-pricing",
      "url": "https://21st.dev/@codeandchill/components/vitra-glass-pricing",
      "username": "codeandchill"
    }
  ],
  "total": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items` | List of component records matching the search or category criteria. |
| `items[].name` | Human-readable display name of the UI component. |
| `items[].slug` | URL-safe identifier string for the component. |
| `items[].url` | Direct web URL to view the component on 21st.dev. |
| `items[].username` | Account handle of the author who published the component. |
| `total` | Total number of component records returned in the response. |

### Notes

- The `category` parameter accepts slugs provided by [www-21st/list-categories](list-categories.md); supplying an unlisted slug returns a not found error.
- Multi-word `query` values match against exact hyphenated tag names first, followed by components where every word appears in the name, description, or tags.
- The `limit` parameter restricts the maximum count of returned components to an integer between 1 and 60.
- Pass the returned `username` and `slug` to [www-21st/get-component](get-component.md) to retrieve the component code and full implementation details.
- Data comes from 21st.dev UI Component Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/www-21st/search-components.json`](../../../catalog/models/www-21st/search-components.json) · Store page: https://www.sandbase.ai/model/www-21st/search-components
