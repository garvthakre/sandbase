# 21st.dev UI Component Registry Get Component API: pricing, parameters and code examples

`www-21st/get-component` · data API · 21st.dev UI Component Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/21st-dev-ui-component-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=www-21st%2Fget-component#inspect)

**Price:** variable (reference: $0.001) · **Modes:** sync

Get metadata for a specific 21st.dev UI component by URL or slug. Retrieve author details, description, framework compatibility, and canonical links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.001)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=www-21st%2Fget-component#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=www-21st%2Fget-component#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "www-21st/get-component", "component": "alwkala/button"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('www-21st/get-component', {'component': 'alwkala/button'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("www-21st/get-component", {
  "component": "alwkala/button"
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
	result, err := c.Run(ctx, "www-21st/get-component", sandbase.Params{
		"component": "alwkala/button",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/www-21st/get-component` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `component` | string | yes | Component identifier as 'username/slug' (e.g. 'alwkala/button') or full 21st.dev/@username/components/slug URL.  |

## Details

This API retrieves structured metadata for a specific UI component hosted on 21st.dev. It requires a component identifier passed either as a username/slug string or as a full 21st.dev component URL. The response includes details such as the component's name, description, author, programming framework, and canonical URL.

### Use cases

- Displaying component metadata cards and documentation snippets inside an internal UI design tool.
- Validating and previewing details when a user submits a 21st.dev link into a design system repository.
- Checking component framework compatibility (such as React) before automated code ingestion.
- Hydrating detailed component views after finding candidate items with www-21st/search-components.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/www-21st/get-component" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"component": "alwkala/button"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `component` | string | Yes | Component identifier as 'username/slug' (e.g. 'alwkala/button') or full 21st.dev/@username/components/slug URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "alwkala",
  "date_published": null,
  "description": "A configurable button with multiple variants, color tones, sizes, shapes and styles (solid, gradient, light, outline), plus built-in loading spinner and lead...",
  "name": "Qahera Button",
  "programming_language": "React",
  "slug": "button",
  "url": "https://21st.dev/@alwkala/components/button",
  "username": "alwkala"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `author` | The handle or username of the creator who published the component. |
| `date_published` | The publication date of the component, or null if not recorded. |
| `description` | A text summary describing the component's features, variants, and behavior. |
| `name` | The human-readable title of the component. |
| `programming_language` | The primary language or framework of the component, such as React. |
| `slug` | The URL-safe component identifier string. |
| `url` | The full canonical URL pointing to the component's page on 21st.dev. |
| `username` | The account username of the component author. |

### Notes

- The component parameter accepts either shorthand identifiers in 'username/slug' format (e.g., 'alwkala/button') or full 'https://21st.dev/@username/components/slug' URLs.
- The date_published field may return null for components that lack an explicit publication timestamp.
- To discover component slugs by keyword or query, use [www-21st/search-components](search-components.md).
- Data comes from 21st.dev UI Component Registry and is returned as the source publishes it.

### Pricing

$0.001 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/www-21st/get-component.json`](../../../catalog/models/www-21st/get-component.json) · Store page: https://www.sandbase.ai/model/www-21st/get-component
