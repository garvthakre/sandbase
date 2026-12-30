# WordPress.org Plugin & Theme Registry Search Themes API: pricing, parameters and code examples

`wordpress/search-themes` · data API · WordPress.org Plugin & Theme Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wordpress-org-plugin-theme-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wordpress%2Fsearch-themes#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding WordPress themes by keyword, tag, or browse feed (popular, featured, new, updated) with version, rating, preview URL, and PHP/WP requirements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wordpress%2Fsearch-themes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wordpress%2Fsearch-themes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wordpress/search-themes"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wordpress/search-themes', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wordpress/search-themes", {});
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
	result, err := c.Run(ctx, "wordpress/search-themes", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wordpress/search-themes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Filter themes by tag slug.  |
| `page` | number |  | 1-based results page (default 1).  |
| `query` | string |  | Search keyword for themes (e.g. 'block', 'portfolio', 'minimal').  |
| `browse` | string |  | Browse curated feed when query/tag is omitted (default 'popular').  |
| `per_page` | number |  | Number of themes per page (default 10, max 50).  |

## Details

This API searches and browses themes listed in the official WordPress.org Theme Directory. It returns theme metadata including version numbers, minimum required WordPress and PHP versions, preview URLs, and rating scores. Requests can filter by search keywords, specific tag slugs, or curated browse feeds such as popular, featured, new, or updated.

### Use cases

- Find lightweight or minimalist themes based on keyword searches like 'portfolio' or 'block'.
- Filter WordPress themes by specific tag slugs to populate curated design categories in a site builder.
- Retrieve preview URLs and screenshot image links to display theme visual previews inside a custom dashboard.
- Check minimum PHP and WordPress core compatibility requirements across top popular themes before installation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wordpress/search-themes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `browse` | string | No | Browse curated feed when query/tag is omitted (default 'popular'). |
| `page` | number | No | 1-based results page (default 1). |
| `per_page` | number | No | Number of themes per page (default 10, max 50). |
| `query` | string | No | Search keyword for themes (e.g. 'block', 'portfolio', 'minimal'). |
| `tag` | string | No | Filter themes by tag slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "author": "WordPress.org",
      "description": "Ipsum is a blank canvas built around the blogging experience, our proposal for what a default theme should be. Named after lorem ipsum, the placeholder that ...",
      "name": "Ipsum",
      "num_ratings": 2,
      "preview_url": "https://wp-themes.com/ipsum/",
      "rating": 100,
      "requires": "7.2",
      "requires_php": "7.4",
      "screenshot_url": "https://ts.w.org/wp-content/themes/ipsum/screenshot.jpg?ver=1.0",
      "slug": "ipsum",
      "url": "https://wordpress.org/themes/ipsum/",
      "version": "1.0"
    }
  ],
  "page": 1,
  "returned": 10,
  "total_pages": 908,
  "total_results": 9080,
  "url": "https://api.wordpress.org/themes/info/1.2/?action=query_themes&request%5Bpage%5D=1&request%5Bper_page%5D=10&request%5Bbrowse%5D=popular"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].name` | The public display title of the theme. |
| `items[].slug` | The unique identifier slug for the theme on WordPress.org. |
| `items[].version` | The latest published version string of the theme. |
| `items[].rating` | The overall theme rating score on a scale from 0 to 100. |
| `items[].num_ratings` | The total count of user reviews submitted for the theme. |
| `items[].preview_url` | The URL to an interactive live preview of the theme. |
| `items[].screenshot_url` | The image URL for the theme preview screenshot. |
| `items[].requires` | The minimum version of WordPress core required to run the theme. |
| `items[].requires_php` | The minimum PHP version required to run the theme. |
| `total_results` | The total number of themes matching the search or browse criteria. |

### Notes

- Pagination uses 1-based indexing with `page`, returning between 1 and 50 themes per request via `per_page` (defaults to 10).
- When `query` and `tag` are omitted, results are drawn from the curated collection specified by `browse`, which defaults to 'popular'.
- To look up the full details and extended metadata for an individual theme slug, use the [wordpress/get-theme](get-theme.md) endpoint.
- Data comes from WordPress.org Plugin & Theme Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wordpress/search-themes.json`](../../../catalog/models/wordpress/search-themes.json) · Store page: https://www.sandbase.ai/model/wordpress/search-themes
