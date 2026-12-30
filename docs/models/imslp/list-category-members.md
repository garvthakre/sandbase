# IMSLP Petrucci Music Library List Category Members API: pricing, parameters and code examples

`imslp/list-category-members` · data API · IMSLP Petrucci Music Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/imslp-petrucci-music-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=imslp%2Flist-category-members#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

List compositions, pages, and subcategories for any IMSLP category. Provide a category name with optional pagination limits to get titles and IDs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=imslp%2Flist-category-members#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=imslp%2Flist-category-members#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "imslp/list-category-members", "category": "Category:Beethoven,_Ludwig_van"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('imslp/list-category-members', {'category': 'Category:Beethoven,_Ludwig_van'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("imslp/list-category-members", {
  "category": "Category:Beethoven,_Ludwig_van"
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
	result, err := c.Run(ctx, "imslp/list-category-members", sandbase.Params{
		"category": "Category:Beethoven,_Ludwig_van",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/imslp/list-category-members` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Items per page (default 20, max 100).  |
| `category` | string | yes | IMSLP category name with or without Category: prefix (e.g. Category:Beethoven,_Ludwig_van).  |
| `continuation` | string |  | Opaque cmcontinue cursor from a previous call.  |

## Details

This API lists musical compositions, pages, or subcategories categorized under a specific IMSLP composer, instrument, or genre. It requires an IMSLP category name and supports optional parameters for pagination and page size limits.

### Use cases

- Retrieve all cataloged compositions for a single composer.
- Fetch works tagged for a specific instrument or ensemble type.
- Traverse genre subcategories to build structured repertoire taxonomies.
- Collect page IDs and titles across a composer catalog to look up detailed sheet music files.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/imslp/list-category-members" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "Category:Beethoven,_Ludwig_van"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | Yes | IMSLP category name with or without Category: prefix (e.g. Category:Beethoven,_Ludwig_van). |
| `continuation` | string | No | Opaque cmcontinue cursor from a previous call. |
| `limit` | number | No | Items per page (default 20, max 100). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category": "Category:Beethoven,_Ludwig_van",
  "continuation": "page|414e204d494e4e412c20574f4f20303131357e7e42454554484f56454e2c204c55445749472056414e0a414e204d494e4e412c20574f4f20313135202842454554484f56454e2c204c554457...",
  "items": [
    {
      "namespace": 0,
      "page_id": 148524,
      "title": "Abbé Stadler, WoO 178 (Beethoven, Ludwig van)",
      "url": "https://imslp.org/wiki/Abbé_Stadler,_WoO_178_(Beethoven,_Ludwig_van)"
    }
  ],
  "limit": 20,
  "source_url": "https://imslp.org/api.php?action=query&list=categorymembers&cmtitle=Category%3ABeethoven%2C_Ludwig_van&cmlimit=20&format=json"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category` | The normalized IMSLP category name queried, including the Category prefix. |
| `continuation` | An opaque pagination cursor string to supply in the continuation parameter of subsequent requests. |
| `items[]` | The list of pages or subcategories belonging to the queried category. |
| `items[].namespace` | The integer MediaWiki namespace ID of the member page (0 represents main content pages). |
| `items[].page_id` | The unique integer identifier of the page on IMSLP. |
| `items[].title` | The full title of the page or musical work. |
| `items[].url` | The direct HTTPS link to the page on the IMSLP wiki. |
| `limit` | The maximum number of items requested and returned per page. |
| `source_url` | The underlying MediaWiki query URL executed for the response. |

### Notes

- The category parameter accepts strings with or without the leading Category: prefix, such as Category:Beethoven,_Ludwig_van or Beethoven,_Ludwig_van.
- Page size defaults to 20 items and allows a maximum of 100 items per request via the limit parameter.
- Pagination is handled sequentially by passing the returned continuation string into the next request.
- To retrieve the raw content or metadata for an item returned in this list, supply the page_id to [imslp/get-page](get-page.md).
- Data comes from IMSLP Petrucci Music Library and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/imslp/list-category-members.json`](../../../catalog/models/imslp/list-category-members.json) · Store page: https://www.sandbase.ai/model/imslp/list-category-members
