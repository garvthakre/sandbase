# DaFont Search Fonts API: pricing, parameters and code examples

`dafont/search-fonts` · data API · DaFont · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/dafont.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=dafont%2Fsearch-fonts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding downloadable fonts, authors, licenses, download counts, and categories matching a query.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=dafont%2Fsearch-fonts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=dafont%2Fsearch-fonts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "dafont/search-fonts", "query": "roboto"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('dafont/search-fonts', {'query': 'roboto'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("dafont/search-fonts", {
  "query": "roboto"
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
	result, err := c.Run(ctx, "dafont/search-fonts", sandbase.Params{
		"query": "roboto",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/dafont/search-fonts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number (default 1).  |
| `query` | string | yes | Font name or keyword to search (e.g. 'roboto', 'pixel', 'handwriting').  |

## Details

The DaFont Search Fonts API searches the DaFont font library by keyword and returns matching fonts with metadata such as download URLs, authors, licenses, and download counts. It requires a text search query and accepts an optional page number for pagination.

### Use cases

- Search for specific font families by name to retrieve their direct download links.
- Filter font options based on license types such as '100% Free' or 'Free for personal use'.
- Discover high-volume fonts matching a style keyword by sorting on download metrics.
- Retrieve author profiles and categorization details for fonts related to a specific theme.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/dafont/search-fonts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "roboto"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page number (default 1). |
| `query` | string | Yes | Font name or keyword to search (e.g. 'roboto', 'pixel', 'handwriting'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": {
    "has_more": false,
    "next_page": null,
    "page": 1
  },
  "items": [
    {
      "archive_size": "1466 K",
      "author": "Google Android Design",
      "author_url": "https://www.dafont.com/google-android-design.d3796",
      "category": "Basic",
      "comments_count": null,
      "download_url": "https://dl.dafont.com/dl/?f=roboto",
      "downloads": 11088632,
      "downloads_yesterday": 804,
      "file_count": 16,
      "license": "100% Free",
      "name": "Roboto",
      "slug": "roboto",
      "subcategory": "Sans serif",
      "url": "https://www.dafont.com/roboto.font"
    }
  ],
  "query": "roboto"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation.has_more` | Boolean flag indicating whether additional pages of results exist. |
| `continuation.page` | The current page index of the returned results. |
| `items[].name` | The display name of the font. |
| `items[].author` | The name of the font creator or design studio. |
| `items[].license` | The usage license assigned to the font, such as '100% Free' or 'Free for personal use'. |
| `items[].archive_size` | The file size of the downloadable font archive, formatted as a string with unit suffix (e.g., '1466 K'). |
| `items[].downloads` | Total cumulative download count for the font as an integer. |
| `items[].download_url` | Direct URL to download the font archive package. |
| `items[].category` | Primary category classification on DaFont, such as 'Basic' or 'Techno'. |
| `items[].file_count` | Number of font files included in the archive, or null if unlisted. |

### Notes

- Pagination is handled by passing an integer to the 'page' parameter; check 'continuation.has_more' and 'continuation.next_page' to verify remaining pages.
- Fields like 'comments_count' and 'file_count' can return null depending on the listing data.
- To look up detailed metadata for an individual font slug returned in the results, use [dafont/get-font](get-font.md).
- Data comes from DaFont and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/dafont/search-fonts.json`](../../../catalog/models/dafont/search-fonts.json) · Store page: https://www.sandbase.ai/model/dafont/search-fonts
