# Vercel Starter Templates API: pricing, parameters and code examples

`vercel/list-templates` · data API · Vercel · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/vercel.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=vercel%2Flist-templates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find a deployable Vercel starter for a framework or use case; read its README, repository and deploy link with `get_page` using the returned `path`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Flist-templates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=vercel%2Flist-templates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "vercel/list-templates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('vercel/list-templates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("vercel/list-templates", {});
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
	result, err := c.Run(ctx, "vercel/list-templates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/vercel/list-templates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words that must all appear in title, framework or description.  |
| `limit` | number |  | Results per call, 1 to 500. Defaults to 24.  |
| `offset` | number |  | Skip this many matches; pass the previous `next_offset` (also the continuation).  |
| `use_case` | string |  | Gallery use-case filter slug, e.g. `ai`, `starter`, `ecommerce`, `blog`.  |
| `framework` | string |  | Gallery framework filter slug, e.g. `next.js`, `nuxt`, `svelte`, `astro`, `remix`.  |

## Details

Returns deployable templates from the Vercel template gallery, including metadata such as title, framework, URL, and summary description. It accepts optional filters for framework slugs, use case slugs, keyword search terms, and pagination controls. Pass empty parameters to list all available templates across the gallery.

### Use cases

- Find official Next.js starters for building AI applications.
- Search for e-commerce template repositories across multiple frontend frameworks.
- Retrieve template slugs and paths to fetch complete template README details via [vercel/get-page](get-page.md).
- List all available Svelte or Astro starter kits listed in the Vercel gallery.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/vercel/list-templates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `framework` | string | No | Gallery framework filter slug, e.g. `next.js`, `nuxt`, `svelte`, `astro`, `remix`. |
| `limit` | number | No | Results per call, 1 to 500. Defaults to 24. |
| `offset` | number | No | Skip this many matches; pass the previous `next_offset` (also the continuation). |
| `q` | string | No | Words that must all appear in title, framework or description. |
| `use_case` | string | No | Gallery use-case filter slug, e.g. `ai`, `starter`, `ecommerce`, `blog`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 24,
  "next_offset": 24,
  "observed_at_ms": 1798475373820,
  "query": {
    "framework": null,
    "limit": 24,
    "offset": 0,
    "q": null,
    "use_case": null
  },
  "sources": [
    {
      "count": 486,
      "title": "Vercel Templates",
      "url": "https://vercel.com/templates.md"
    }
  ],
  "templates": [
    {
      "description": "Three forms use Jev and AI SDK to route submissions by context.",
      "framework": "next.js",
      "markdown_url": "https://vercel.com/templates/next.js/jev-and-ai-sdk.md",
      "path": "templates/next.js/jev-and-ai-sdk",
      "slug": "jev-and-ai-sdk",
      "title": "Jev x AI SDK Form Router",
      "url": "https://vercel.com/templates/next.js/jev-and-ai-sdk"
    }
  ],
  "total_count": 486
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of template items returned in the current page. |
| `next_offset` | Offset integer to provide in subsequent requests to retrieve the next page of results, or null when at the end. |
| `total_count` | Total number of templates matching the applied search and filter criteria. |
| `observed_at_ms` | Timestamp representing when the response data was captured, in Unix epoch milliseconds. |
| `templates[].title` | Display title of the Vercel template. |
| `templates[].slug` | Unique URL identifier slug for the template. |
| `templates[].framework` | Frontend framework associated with the template, such as next.js or eve. |
| `templates[].path` | Relative path identifier for the template page, suitable for querying with [vercel/get-page](get-page.md). |
| `templates[].description` | Short summary text describing the template functionality and architecture. |
| `templates[].url` | Public URL pointing to the template listing on Vercel. |

### Notes

- When filtering by both `framework` and `use_case`, the API returns templates that match both categories simultaneously.
- Pagination is controlled using `limit` (between 1 and 500, default 24) and `offset`, continuing with the returned `next_offset` value.
- The `q` parameter requires all included words to match within the template's title, framework, or description.
- Template content, setup instructions, and repository links can be retrieved by passing the `templates[].path` to [vercel/get-page](get-page.md).
- Data comes from Vercel and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/vercel/list-templates.json`](../../../catalog/models/vercel/list-templates.json) · Store page: https://www.sandbase.ai/model/vercel/list-templates
