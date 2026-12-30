# Curated List Shelf Sites API: pricing, parameters and code examples

`curated-design/list-shelf-sites` · data API · Curated · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/curated.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=curated-design%2Flist-shelf-sites#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The public route for the issue's 'filter by style' (dark, minimal, ...) or by tag (saas, ecommerce, ...).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=curated-design%2Flist-shelf-sites#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=curated-design%2Flist-shelf-sites#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "curated-design/list-shelf-sites", "slug": "dark"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('curated-design/list-shelf-sites', {'slug': 'dark'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("curated-design/list-shelf-sites", {
  "slug": "dark"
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
	result, err := c.Run(ctx, "curated-design/list-shelf-sites", sandbase.Params{
		"slug": "dark",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/curated-design/list-shelf-sites` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternative to `slug`: a pasted shelf URL such as https://curated.design/inspiration/dark/?page=2 (its page query is used unless `page` is given). Pattern:…  |
| `page` | number |  | 1-based page; 32 cards per page. Defaults to 1.  |
| `slug` | string |  | Shelf slug: an industry (agency, portfolio, ...), a style (dark, minimal, ...) or a tag (saas, ai, ...). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |

## Details

This endpoint returns website cards listed on a curated inspiration shelf, organized by visual style, industry, or feature tag. It requires either a category `slug` or a shelf `url`, with an optional `page` number. The response provides shelf metadata, pagination counts, and an array of websites with titles, live URLs, preview images, and video recordings.

### Use cases

- Display website design examples filtered by aesthetic themes like dark mode, minimalism, or pastel.
- Browse portfolio and landing page designs grouped by industry tags such as agency or SaaS.
- Build a paginated UI gallery using hosted thumbnail images and video screencasts.
- Gather live destination URLs for benchmarking interactions across specific web design categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/curated-design/list-shelf-sites" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "dark"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page; 32 cards per page. Defaults to 1. |
| `slug` | string | No | Shelf slug: an industry (agency, portfolio, ...), a style (dark, minimal, ...) or a tag (saas, ai, ...). Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `url` | string | No | Alternative to `slug`: a pasted shelf URL such as https://curated.design/inspiration/dark/?page=2 (its page query is used unless `page` is given). Pattern: ^https?://(www\.)?curated\.design/inspiration/[a-z0-9-]+/?(\?.*)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 36,
  "description": "Sites that ship dark as the default rather than as a toggle nobody finds. All of them are live, so you can check the contrast yourself.",
  "name": "Dark mode website examples",
  "next_page": 2,
  "observed_at_ms": 1798478188370,
  "page": 1,
  "page_count": 12,
  "sites": [
    {
      "detail_url": "https://curated.design/sites/s/331893/",
      "id": 331893,
      "thumbnail": "https://craftwork-files.b-cdn.net/bunny-s3-v2/previews/88bcabb3-18bc-4351-90f7-854ec69e7383/www.deadwater.fr_.png?width=800",
      "title": "Deadwater",
      "url": "https://www.deadwater.fr/",
      "video": "https://craftwork-files.b-cdn.net/bunny-s3-v2/previews/18108c58-4bc1-4ad4-9871-96abbff709da/Built-in-Retina-Display.mp4"
    }
  ],
  "slug": "dark",
  "source_url": "https://curated.design/inspiration/dark/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The public title of the inspiration shelf. |
| `description` | A brief editorial explanation of the shelf's theme or curation criteria. |
| `page` | The current 1-based page number. |
| `page_count` | The total number of available pages for this shelf. |
| `next_page` | The 1-based index of the next page, or null if on the last page. |
| `sites[].id` | Unique integer identifier for the website. |
| `sites[].title` | The display name of the featured website. |
| `sites[].url` | The external live URL of the featured website. |
| `sites[].thumbnail` | Direct URL to a static preview image of the website. |
| `sites[].video` | Direct URL to an MP4 video recording demonstrating site interactions. |

### Notes

- Requests require either a `slug` (obtainable via [curated-design/list-filters](list-filters.md)) or a full shelf `url`.
- Supplying an invalid slug or requesting a `page` value greater than `page_count` returns a not found response.
- To retrieve complete font, color, and tagging details for an item, query [curated-design/get-site](get-site.md) using `sites[].id`.
- Data comes from Curated and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/curated-design/list-shelf-sites.json`](../../../catalog/models/curated-design/list-shelf-sites.json) · Store page: https://www.sandbase.ai/model/curated-design/list-shelf-sites
