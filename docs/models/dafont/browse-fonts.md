# DaFont Font Catalog API: pricing, parameters and code examples

`dafont/browse-fonts` · data API · DaFont · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dafont.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dafont%2Fbrowse-fonts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing the most popular fonts, recently added fonts, or fonts in a specific DaFont theme category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dafont%2Fbrowse-fonts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dafont%2Fbrowse-fonts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dafont/browse-fonts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dafont/browse-fonts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dafont/browse-fonts", {});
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
	result, err := c.Run(ctx, "dafont/browse-fonts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dafont/browse-fonts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | Listing feed: 'top' (default), 'new', or 'category'.  |
| `page` | number |  | Page number (default 1).  |
| `category_id` | number |  | Required when feed is 'category' (e.g. 501 for Sans serif, 101 for Cartoon).  |

## Details

This API retrieves paginated font listings from DaFont, including top-ranked, newly added, or category-specific fonts. It accepts an optional listing feed type, a page number, and a category identifier when browsing by category.

### Use cases

- Displaying a leaderboard of the most popular fonts sorted by daily and total downloads.
- Monitoring newly released fonts to update design resource catalogs automatically.
- Filtering font collections by design categories such as Sans serif, Script, or Cartoon.
- Powering paginated font discovery galleries in creative and desktop publishing software.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dafont/browse-fonts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | number | No | Required when feed is 'category' (e.g. 501 for Sans serif, 101 for Cartoon). |
| `feed` | string | No | Listing feed: 'top' (default), 'new', or 'category'. |
| `page` | number | No | Page number (default 1). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_id": null,
  "continuation": {
    "has_more": true,
    "next_page": 2,
    "page": 1
  },
  "feed": "top",
  "items": [
    {
      "archive_size": "496 K",
      "author": "Typodermic Fonts",
      "author_url": "https://www.dafont.com/typodermic-fonts.d1705",
      "category": "Basic",
      "comments_count": null,
      "download_url": "https://dl.dafont.com/dl/?f=coolvetica",
      "downloads": 16958393,
      "downloads_yesterday": 5048,
      "file_count": 5,
      "license": "Free for personal use",
      "name": "1. Coolvetica",
      "slug": "coolvetica",
      "subcategory": "Sans serif",
      "url": "https://www.dafont.com/coolvetica.font"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation.has_more` | Indicates whether additional pages of font listings are available. |
| `continuation.next_page` | The page number to pass in subsequent requests to fetch the next set of fonts. |
| `feed` | The active listing feed type, such as 'top', 'new', or 'category'. |
| `items[].name` | The display name of the font, which may include ranking numbers in list views. |
| `items[].slug` | The URL-safe string identifier for the font. |
| `items[].author` | The name of the font designer, foundry, or uploader. |
| `items[].download_url` | Direct URL to download the font archive package. |
| `items[].downloads` | Total lifetime download count for the font. |
| `items[].downloads_yesterday` | Number of times the font was downloaded on the previous day. |
| `items[].license` | The usage licensing terms assigned to the font, such as 'Free for personal use'. |

### Notes

- When `feed` is set to 'category', `category_id` is required; category numbers can be discovered via [dafont/list-categories](list-categories.md).
- Pagination is controlled by passing the `page` integer parameter, with pagination progress tracked in the `continuation` object.
- Detailed metadata for individual fonts returned in `items` can be fetched using [dafont/get-font](get-font.md).
- Data comes from DaFont and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dafont/browse-fonts.json`](../../../catalog/models/dafont/browse-fonts.json) · Store page: https://www.sandbase.ai/model/dafont/browse-fonts
