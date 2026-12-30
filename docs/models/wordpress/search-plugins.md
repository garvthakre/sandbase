# WordPress.org Plugin & Theme Registry Search Plugins API: pricing, parameters and code examples

`wordpress/search-plugins` · data API · WordPress.org Plugin & Theme Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wordpress-org-plugin-theme-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wordpress%2Fsearch-plugins#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering WordPress plugins by keyword, tag, or curated browse feed (popular, featured, updated, new) with install counts, ratings, and compatibility versions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wordpress%2Fsearch-plugins#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wordpress%2Fsearch-plugins#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wordpress/search-plugins"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wordpress/search-plugins', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wordpress/search-plugins", {});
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
	result, err := c.Run(ctx, "wordpress/search-plugins", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wordpress/search-plugins` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Filter plugins by WordPress.org tag slug.  |
| `page` | number |  | 1-based results page (default 1).  |
| `query` | string |  | Search keyword for plugins (e.g. 'seo', 'woocommerce', 'cache').  |
| `browse` | string |  | Browse curated feed when query/tag is omitted (default 'popular').  |
| `per_page` | number |  | Number of plugins per page (default 10, max 50).  |

## Details

This API searches and browses the official WordPress.org Plugin Directory, returning matching plugins with metadata including active installations, ratings, download links, and system requirements. It accepts search keywords, tag slugs, or curated browse views along with pagination parameters.

### Use cases

- Find the most popular plugins matching a specific functional tag or keyword.
- Check minimum PHP and WordPress core version requirements across top-ranked plugins.
- Retrieve direct zip download URLs and version tags for automated plugin installers.
- Monitor plugin update timestamps, review counts, and active installation figures.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wordpress/search-plugins" \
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
| `per_page` | number | No | Number of plugins per page (default 10, max 50). |
| `query` | string | No | Search keyword for plugins (e.g. 'seo', 'woocommerce', 'cache'). |
| `tag` | string | No | Filter plugins by WordPress.org tag slug. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "active_installs": 10000000,
      "author": "Elementor",
      "download_link": "https://downloads.wordpress.org/plugin/elementor.4.4.4.zip",
      "homepage": "https://elementor.com/?utm_source=wp-plugins&utm_campaign=plugin-uri&utm_medium=wp-dash",
      "last_updated": "2026-12-21 1:56pm GMT",
      "name": "Elementor Agent Ready Website Builder",
      "num_ratings": 7345,
      "rating": 90,
      "requires": "6.8",
      "requires_php": "7.4",
      "short_description": "Build WordPress sites visually or with AI. Atomic Editor, design systems, MCP for Claude, Codex and Cursor, and Agent Ready tools.",
      "slug": "elementor",
      "tags": [
        "ai"
      ],
      "tested": "7.2",
      "url": "https://wordpress.org/plugins/elementor/",
      "version": "4.4.4"
    }
  ],
  "page": 1,
  "returned": 10,
  "total_pages": 8063,
  "total_results": 80624,
  "url": "https://api.wordpress.org/plugins/info/1.2/?action=query_plugins&request%5Bpage%5D=1&request%5Bper_page%5D=10&request%5Bbrowse%5D=popular"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].slug` | The unique URL identifier for the plugin on WordPress.org. |
| `items[].name` | The display title of the plugin. |
| `items[].active_installs` | The estimated count of active installations. |
| `items[].rating` | The user rating percentage score out of 100. |
| `items[].download_link` | The direct HTTPS URL to download the plugin's zip archive for the current release. |
| `items[].requires` | The minimum WordPress core version needed to run the plugin. |
| `items[].requires_php` | The minimum PHP runtime version required by the plugin. |
| `items[].tags[]` | A tag keyword associated with the plugin classification. |
| `page` | The current 1-based page number returned in the response. |
| `total_results` | The total number of plugins matching the browse or query criteria. |

### Notes

- When neither query nor tag is specified, results default to the 'popular' browse feed.
- Results support 1-based pagination via page, with per_page capped at a maximum of 50 items.
- To look up complete details for an individual plugin by slug, use [wordpress/get-plugin](get-plugin.md).
- To discover WordPress themes rather than plugins, use [wordpress/search-themes](search-themes.md).
- Data comes from WordPress.org Plugin & Theme Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wordpress/search-plugins.json`](../../../catalog/models/wordpress/search-plugins.json) · Store page: https://www.sandbase.ai/model/wordpress/search-plugins
