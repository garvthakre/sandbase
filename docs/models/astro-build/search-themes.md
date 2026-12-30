# Astro Web Framework Directory & Blog Search Themes API: pricing, parameters and code examples

`astro-build/search-themes` · data API · Astro Web Framework Directory & Blog · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/astro-web-framework-directory-blog.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=astro-build%2Fsearch-themes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering Astro starter templates and themes filtered by topic or pricing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=astro-build%2Fsearch-themes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=astro-build%2Fsearch-themes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "astro-build/search-themes", "query": "starlight"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('astro-build/search-themes', {'query': 'starlight'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("astro-build/search-themes", {
  "query": "starlight"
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
	result, err := c.Run(ctx, "astro-build/search-themes", sandbase.Params{
		"query": "starlight",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/astro-build/search-themes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number (default 1).  |
| `limit` | number |  | Maximum number of themes to return (default 18).  |
| `price` | string |  | Optional price filter: free or paid.  |
| `query` | string |  | Optional search keyword (e.g. starlight, blog, portfolio, saas).  |

## Details

This API searches and returns starter templates and themes from the Astro themes directory. It accepts an optional search query, price tier filter, page number, and result limit. Each result contains theme metadata including title, description, slug, and direct page URL.

### Use cases

- Filtering for Starlight-compatible documentation themes to kickstart a developer portal.
- Searching for free blog and portfolio starter templates to scaffold a personal website.
- Building an internal catalog of community and official Astro templates for engineering teams.
- Querying paid commercial themes available across the Astro ecosystem.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/astro-build/search-themes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "starlight"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of themes to return (default 18). |
| `page` | number | No | Page number (default 1). |
| `price` | string | No | Optional price filter: free or paid. |
| `query` | string | No | Optional search keyword (e.g. starlight, blog, portfolio, saas). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "description": "Free Astro docs template on Starlight with an Ask AI dialog that answers only from your own pages. Pagefind retrieval, llms.txt, Lighthouse 100, MIT.",
      "price_label": null,
      "slug": "astro-ai-docs",
      "title": "Astro AI Docs",
      "url": "https://astro.build/themes/details/astro-ai-docs/"
    }
  ],
  "page": 1,
  "returned": 15,
  "url": "https://astro.build/themes/1/?search=starlight"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of theme objects matching the search criteria. |
| `items[].description` | Summary text describing the features, stack, and capabilities of the theme. |
| `items[].price_label` | Pricing label string for the theme, or null if omitted. |
| `items[].slug` | Unique URL-safe identifier string for the theme. |
| `items[].title` | Display title of the theme. |
| `items[].url` | Full URL to the theme's detail page on astro.build. |
| `page` | Current page number of the returned result set. |
| `returned` | Count of theme items returned in this response payload. |
| `url` | The astro.build directory URL corresponding to the search parameters. |

### Notes

- Pagination defaults to page 1 with up to 18 themes returned per page unless overridden by the limit parameter.
- The price parameter only accepts 'free' or 'paid' to filter listings.
- You can take the slug value from items[] and pass it to [astro-build/get-theme](get-theme.md) to fetch full theme specifications.
- Data comes from Astro Web Framework Directory & Blog and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/astro-build/search-themes.json`](../../../catalog/models/astro-build/search-themes.json) · Store page: https://www.sandbase.ai/model/astro-build/search-themes
