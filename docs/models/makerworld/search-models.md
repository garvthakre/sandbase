# MakerWorld Model Search API: pricing, parameters and code examples

`makerworld/search-models` · data API · MakerWorld · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/makerworld.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=makerworld%2Fsearch-models#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to find design ids from a product description.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Fsearch-models#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=makerworld%2Fsearch-models#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "makerworld/search-models", "keyword": "phone stand", "limit": 5}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('makerworld/search-models', {'keyword': 'phone stand', 'limit': 5})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("makerworld/search-models", {
  "keyword": "phone stand",
  "limit": 5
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
	result, err := c.Run(ctx, "makerworld/search-models", sandbase.Params{
		"keyword": "phone stand",
		"limit": 5,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/makerworld/search-models` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted MakerWorld search URL (https://makerworld.com/en/search/models?keyword=...). Alternative to keyword.  |
| `sort` | string |  | MakerWorld orderBy: score (relevance), hotScore (trending), newUploads, downloadCount, likeCount.  |
| `limit` | number |  | Limit.  |
| `offset` | number |  | Result offset; pass next_offset from the previous page.  |
| `keyword` | string |  | Search text, e.g. "phone stand".  |
| `printer` | string |  | Bambu device model code to restrict print profiles to (N2S = A1, N1 = A1 mini, C12 = P1S, BL-P001 = X1 Carbon, O1D = H2D). Pattern: ^[A-Za-z0-9-]{1,16}$.  |

## Details

Returns a paginated list of 3D model cards from MakerWorld matching a search term or search URL. Each result includes design identifiers, creator profiles, engagement counts, licensing details, and associated tags. It requires a text keyword or a MakerWorld search URL, with optional sorting and hardware printer filters.

### Use cases

- Search for specific printable designs by name or feature to retrieve their model IDs.
- Filter searchable print profiles to those compatible with specific Bambu Lab 3D printers.
- Discover trending or most-downloaded 3D models within a specific category or topic.
- Fetch related search terms to offer auto-suggestions in a search interface.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/makerworld/search-models" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"keyword": "phone stand", "limit": 5}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `keyword` | string | No | Search text, e.g. "phone stand". |
| `limit` | number | No | Limit. |
| `offset` | number | No | Result offset; pass next_offset from the previous page. |
| `printer` | string | No | Bambu device model code to restrict print profiles to (N2S = A1, N1 = A1 mini, C12 = P1S, BL-P001 = X1 Carbon, O1D = H2D). Pattern: ^[A-Za-z0-9-]{1,16}$. |
| `sort` | string | No | MakerWorld orderBy: score (relevance), hotScore (trending), newUploads, downloadCount, likeCount. |
| `url` | string | No | A pasted MakerWorld search URL (https://makerworld.com/en/search/models?keyword=...). Alternative to keyword. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "keyword": "phone stand",
  "limit": 5,
  "next_offset": 5,
  "observed_at_ms": 1798333159825,
  "offset": 0,
  "printer": null,
  "related_searches": [
    "phone holder"
  ],
  "results": [
    {
      "boost_count": 2208,
      "collection_count": 98368,
      "comment_count": 1289,
      "contest": null,
      "cover": "https://makerworld.bblmw.com/makerworld/model/1369175920/US9ed59c39f449a5/5xhki0dlgd/design/ae364883d7e5cbe8.jpg",
      "created_at": "2025-02-08T18:49:02Z",
      "creator": {
        "avatar": "https://makerworld.bblmw.com/makerworld/user/20260528/1369175920/a4169f920dde8528.png",
        "certificated": false,
        "handle": "mgm86",
        "name": "mgm86",
        "uid": 1369175920,
        "url": "https://makerworld.com/en/@mgm86"
      },
      "design_type": 0,
      "download_count": 166798,
      "id": 1087279,
      "is_exclusive": true,
      "is_printable": true,
      "is_staff_picked": false,
      "license": "Standard Digital File License",
      "like_count": 32670,
      "nsfw": false,
      "print_count": 127236,
      "slug": "small-smartphone-stand-print-in-place-design",
      "tags": [
        "smartphone"
      ],
      "title": "Small smartphone stand  -  print in place design",
      "url": "https://makerworld.com/en/models/1087279-small-smartphone-stand-print-in-place-design"
    }
  ],
  "sort": "score",
  "total": 3523
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of models matching the search criteria across all pages. |
| `next_offset` | Offset number to pass in subsequent requests to retrieve the next page of results. |
| `related_searches[]` | Suggested alternate search terms related to the submitted keyword. |
| `results[].id` | Unique integer identifier for the 3D model design. |
| `results[].title` | Title of the 3D model design as displayed by the creator. |
| `results[].download_count` | Total number of times the model files have been downloaded. |
| `results[].print_count` | Total number of successful prints recorded for this design. |
| `results[].creator.uid` | Numeric user identifier for the designer who uploaded the model. |
| `results[].license` | License classification governing the usage and distribution of the model files. |
| `results[].tags[]` | User-defined keyword tag assigned to categorize the design. |

### Notes

- Pagination is controlled using the `offset` parameter, setting it to the returned `next_offset` value to fetch successive batches.
- Filter results to specific Bambu Lab printer hardware profiles by setting `printer` to device codes such as `N2S` (A1), `N1` (A1 mini), `C12` (P1S), or `BL-P001` (X1 Carbon).
- Pass a model's `results[].id` into [makerworld/get-model](get-model.md) to view print profiles, slicing configurations, and printing time estimates.
- Data comes from MakerWorld and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/makerworld/search-models.json`](../../../catalog/models/makerworld/search-models.json) · Store page: https://www.sandbase.ai/model/makerworld/search-models
