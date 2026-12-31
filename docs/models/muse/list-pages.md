# Muse Page Directory API: pricing, parameters and code examples

`muse/list-pages` · data API · Muse · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/muse.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=muse%2Flist-pages#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Discovering public product, business, security, support, policy, and blog URLs on muse.ai.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=muse%2Flist-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=muse%2Flist-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "muse/list-pages"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('muse/list-pages', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("muse/list-pages", {});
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
	result, err := c.Run(ctx, "muse/list-pages", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/muse/list-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of URLs to return (default 20, max 50).  |
| `query` | string |  | Optional keyword filter on URL path.  |
| `section` | string |  | Optional section filter ('page' or 'blog').  |

## Details

This API returns public URLs and paths indexed from the muse.ai sitemap. It accepts optional filters for site section and URL path keywords, as well as an optional result limit.

### Use cases

- Discover public product, business, security, and policy page URLs for crawling or monitoring.
- Find all blog post URLs published on muse.ai.
- Filter for specific topics by matching keywords against URL path segments.
- Collect page URLs to extract their content using muse/get-page.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/muse/list-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of URLs to return (default 20, max 50). |
| `query` | string | No | Optional keyword filter on URL path. |
| `section` | string | No | Optional section filter ('page' or 'blog'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "items": [
    {
      "lastmod": null,
      "path": "/",
      "section": "page",
      "url": "https://muse.ai/"
    }
  ],
  "sitemap_url": "https://muse.ai/sitemap.xml",
  "total_matches": 13
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[]` | List of URLs and metadata matching the query parameters. |
| `items[].lastmod` | Last modification timestamp from the sitemap, or null if not provided. |
| `items[].path` | Relative path of the page on muse.ai. |
| `items[].section` | Content type section for the URL, such as 'page' or 'blog'. |
| `items[].url` | Full canonical URL of the public page. |
| `sitemap_url` | Source XML sitemap URL used to generate the listings. |
| `total_matches` | Total count of sitemap URLs matching the specified filters. |

### Notes

- The limit parameter controls the number of results returned, defaulting to 20 with a maximum of 50.
- Set the section parameter to either 'page' or 'blog' to isolate standard site pages from articles.
- To extract the HTML or text content of any discovered URL, pass it to [muse/get-page](get-page.md).
- To browse structured article listings specifically, consider [muse/list-blog-posts](list-blog-posts.md).
- Data comes from Muse and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/muse/list-pages.json`](../../../catalog/models/muse/list-pages.json) · Store page: https://www.sandbase.ai/model/muse/list-pages
