# WordPress.org Plugin & Theme Registry Get Theme API: pricing, parameters and code examples

`wordpress/get-theme` · data API · WordPress.org Plugin & Theme Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wordpress-org-plugin-theme-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wordpress%2Fget-theme#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Inspecting a WordPress theme's version, author, downloads, rating, preview URL, tags, and PHP/WP requirements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wordpress%2Fget-theme#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wordpress%2Fget-theme#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wordpress/get-theme", "slug": "twentytwentyfive"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wordpress/get-theme', {'slug': 'twentytwentyfive'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wordpress/get-theme", {
  "slug": "twentytwentyfive"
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
	result, err := c.Run(ctx, "wordpress/get-theme", sandbase.Params{
		"slug": "twentytwentyfive",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wordpress/get-theme` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Theme slug (e.g. 'twentytwentyfive') or full wordpress.org/themes/... URL.  |

## Details

This API retrieves metadata for a specific theme hosted on WordPress.org. It requires a single parameter, slug, which accepts either the theme's slug or its full WordPress.org directory URL. The response includes version details, compatibility requirements, download links, preview URLs, and community ratings.

### Use cases

- Verify minimum WordPress and PHP version requirements prior to deploying a theme.
- Fetch the direct ZIP download link and latest version string for automated theme updates.
- Display theme preview URLs, screenshots, and ratings within a custom dashboard.
- Track theme popularity and maintenance activity using download counts and update dates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wordpress/get-theme" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "twentytwentyfive"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Theme slug (e.g. 'twentytwentyfive') or full wordpress.org/themes/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "author": "WordPress.org",
  "description": "Twenty Twenty-Five emphasizes simplicity and adaptability. It offers flexible design options, supported by a variety of patterns for different page types, su...",
  "download_link": "https://downloads.wordpress.org/theme/twentytwentyfive.1.5.zip",
  "downloaded": 11716986,
  "last_updated": "2026-05-20",
  "name": "Twenty Twenty-Five",
  "num_ratings": 13,
  "preview_url": "https://wp-themes.com/twentytwentyfive/",
  "rating": 84,
  "requires": "6.7",
  "requires_php": "7.2",
  "screenshot_url": "https://ts.w.org/wp-content/themes/twentytwentyfive/screenshot.png?ver=1.5",
  "slug": "twentytwentyfive",
  "tags": [
    "accessibility-ready"
  ],
  "url": "https://wordpress.org/themes/twentytwentyfive/",
  "version": "1.5"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The official display name of the theme. |
| `version` | The current version string of the theme. |
| `download_link` | Direct URL to download the current theme ZIP archive. |
| `downloaded` | The total cumulative number of theme downloads. |
| `last_updated` | The date the theme was last updated, in YYYY-MM-DD format. |
| `rating` | Overall user rating score on a scale from 0 to 100. |
| `requires` | The minimum WordPress version required to run the theme. |
| `requires_php` | The minimum PHP version required to run the theme. |
| `preview_url` | Web address for an interactive live demo of the theme. |
| `tags[]` | Feature and styling tags associated with the theme on WordPress.org. |

### Notes

- The slug input accepts either a plain slug (such as 'twentytwentyfive') or a full WordPress.org theme URL.
- User ratings are represented as an integer percentage from 0 to 100 based on the total reviews counted in num_ratings.
- To find valid slugs by keyword or category, use [wordpress/search-themes](search-themes.md).
- Data comes from WordPress.org Plugin & Theme Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wordpress/get-theme.json`](../../../catalog/models/wordpress/get-theme.json) · Store page: https://www.sandbase.ai/model/wordpress/get-theme
