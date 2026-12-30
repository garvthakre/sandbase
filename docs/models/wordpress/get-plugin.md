# WordPress.org Plugin & Theme Registry Get Plugin API: pricing, parameters and code examples

`wordpress/get-plugin` · data API · WordPress.org Plugin & Theme Registry · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wordpress-org-plugin-theme-registry.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wordpress%2Fget-plugin#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking version, active installs, WordPress/PHP compatibility, support resolution metrics, tags, and download link for a specific plugin.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wordpress%2Fget-plugin#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wordpress%2Fget-plugin#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wordpress/get-plugin", "slug": "akismet"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wordpress/get-plugin', {'slug': 'akismet'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wordpress/get-plugin", {
  "slug": "akismet"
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
	result, err := c.Run(ctx, "wordpress/get-plugin", sandbase.Params{
		"slug": "akismet",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wordpress/get-plugin` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Plugin slug (e.g. 'akismet') or full wordpress.org/plugins/... URL.  |

## Details

This API retrieves detailed metadata for an individual plugin hosted on the WordPress.org plugin directory. It requires either the plugin slug or the complete WordPress.org plugin URL as input. The response includes installation numbers, compatibility requirements, review ratings, release dates, and direct download links.

### Use cases

- Verify the minimum required PHP and WordPress versions before installing or updating a plugin.
- Retrieve the direct .zip download link for automated deployment pipelines or staging environments.
- Monitor active installation counts and community review ratings to evaluate plugin popularity and reliability.
- Track open and resolved support thread counts to assess maintainer responsiveness.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wordpress/get-plugin" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "akismet"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `slug` | string | Yes | Plugin slug (e.g. 'akismet') or full wordpress.org/plugins/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "active_installs": 5000000,
  "added": "2005-10-20",
  "author": "Automattic",
  "author_profile": "https://profiles.wordpress.org/automattic/",
  "description_excerpt": "The best anti-spam protection to block spam comments and spam in a contact form. The most trusted antispam solution for WordPress and WooCommerce. Akismet ch...",
  "download_link": "https://downloads.wordpress.org/plugin/akismet.5.7.2.zip",
  "homepage": "https://akismet.com/",
  "last_updated": "2026-12-08 11:33am GMT",
  "name": "Akismet Anti-spam: Spam Protection",
  "num_ratings": 1187,
  "rating": 94,
  "requires": "5.8",
  "requires_php": "7.2",
  "slug": "akismet",
  "support_threads": 1,
  "support_threads_resolved": 1,
  "tags": [
    "anti-spam"
  ],
  "tested": "7.2",
  "url": "https://wordpress.org/plugins/akismet/",
  "version": "5.7.2"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `slug` | The unique URL identifier for the plugin on WordPress.org. |
| `version` | The latest published version string of the plugin. |
| `active_installs` | The estimated number of active sites running the plugin, rounded to significant figures. |
| `download_link` | Direct HTTPS URL to download the latest plugin release as a .zip archive. |
| `requires` | The minimum version of WordPress core needed to run the plugin. |
| `requires_php` | The minimum version of PHP required by the plugin. |
| `rating` | Aggregate community rating score expressed as an integer percentage from 0 to 100. |
| `support_threads_resolved` | The number of support forum threads marked as resolved within the tracking period. |
| `tags[]` | Category keyword associated with the plugin on the directory. |

### Notes

- The `slug` parameter accepts either an isolated slug such as `akismet` or a full URL like `https://wordpress.org/plugins/akismet/`.
- Date fields like `last_updated` return formatted string timestamps including timezone indicators rather than ISO 8601 values.
- To find plugin identifiers before querying metadata, use [wordpress/search-plugins](search-plugins.md).
- Data comes from WordPress.org Plugin & Theme Registry and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wordpress/get-plugin.json`](../../../catalog/models/wordpress/get-plugin.json) · Store page: https://www.sandbase.ai/model/wordpress/get-plugin
