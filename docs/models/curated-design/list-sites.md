# Curated Site Directory API: pricing, parameters and code examples

`curated-design/list-sites` · data API · Curated · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/curated.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=curated-design%2Flist-sites#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The default listing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=curated-design%2Flist-sites#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=curated-design%2Flist-sites#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "curated-design/list-sites"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('curated-design/list-sites', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("curated-design/list-sites", {});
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
	result, err := c.Run(ctx, "curated-design/list-sites", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/curated-design/list-sites` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `offset` | number |  | Zero-based offset into the feed; pass the previous page's `next_offset`.  |
| `category` | string |  | Industry category slug as used on the home page buttons and the /inspiration/ industry shelves (agency, artificial-intelligence, assets, design-tools, desktop-apps, development-tools, shops, education, finance,…  |

## Details

This API returns featured websites from Curated's public design gallery ordered with newest additions first. It accepts an optional industry category slug to filter results and an offset for pagination. Each entry provides metadata including site identifiers, live URLs, and media preview links.

### Use cases

- Displaying a feed of newly featured web designs on an inspiration dashboard.
- Filtering web design showcases by specific industry categories like finance or portfolio.
- Fetching video and image preview assets to render design card previews.
- Cataloging curated design references and live URLs into an internal database.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/curated-design/list-sites" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Industry category slug as used on the home page buttons and the /inspiration/ industry shelves (agency, artificial-intelligence, assets, design-tools, desktop-apps, development-tools, shops, education, finance, marketing, mobile-apps, portfolio, productivity, tech, web-apps, web3). Omit for all sites. An unknown slug is not_found. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |
| `offset` | number | No | Zero-based offset into the feed; pass the previous page's `next_offset`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": null,
  "count": 35,
  "has_more": true,
  "next_offset": 35,
  "observed_at_ms": 1798475664513,
  "offset": 0,
  "sites": [
    {
      "cover_alt": null,
      "detail_url": "https://curated.design/sites/s/331893/",
      "id": 331893,
      "sponsored": false,
      "thumbnail": "https://craftwork-files.b-cdn.net/bunny-s3-v2/previews/88bcabb3-18bc-4351-90f7-854ec69e7383/www.deadwater.fr_.png",
      "title": "Deadwater",
      "url": "https://www.deadwater.fr/",
      "video": "https://craftwork-files.b-cdn.net/bunny-s3-v2/previews/18108c58-4bc1-4ad4-9871-96abbff709da/Built-in-Retina-Display.mp4"
    }
  ],
  "source_url": "https://curated.design/api/sites-feed/?offset=0",
  "total": 2948
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The category slug applied to filter the feed, or null if returning all sites. |
| `has_more` | Boolean indicating whether additional pages of sites are available. |
| `next_offset` | The offset value to pass into the next request to fetch the subsequent page of results. |
| `total` | Total number of sites available in the gallery matching the query. |
| `sites[].id` | Unique integer identifier for the curated site. |
| `sites[].title` | Name or title of the featured website. |
| `sites[].url` | Live public URL of the featured website. |
| `sites[].thumbnail` | URL pointing to the static preview image file for the site. |
| `sites[].video` | URL pointing to the MP4 preview video recording of the site. |

### Notes

- Paginate through results by passing the integer from `next_offset` into the `offset` parameter of subsequent requests.
- Industry slugs for the `category` parameter can be discovered via [curated-design/list-filters](list-filters.md); invalid slugs return a not found error.
- To filter by visual styles or tags such as dark mode or SaaS, use [curated-design/list-shelf-sites](list-shelf-sites.md) instead.
- Data comes from Curated and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/curated-design/list-sites.json`](../../../catalog/models/curated-design/list-sites.json) · Store page: https://www.sandbase.ai/model/curated-design/list-sites
