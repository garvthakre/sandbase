# IMSLP Petrucci Music Library Search Pages API: pricing, parameters and code examples

`imslp/search-pages` · data API · IMSLP Petrucci Music Library · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/imslp-petrucci-music-library.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=imslp%2Fsearch-pages#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Finding IMSLP work titles, composers, opus numbers, or category pages matching a search query.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=imslp%2Fsearch-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=imslp%2Fsearch-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "imslp/search-pages", "query": "Beethoven"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('imslp/search-pages', {'query': 'Beethoven'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("imslp/search-pages", {
  "query": "Beethoven"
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
	result, err := c.Run(ctx, "imslp/search-pages", sandbase.Params{
		"query": "Beethoven",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/imslp/search-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Results per page (default 20, max 100).  |
| `query` | string | yes | Search query (e.g. Beethoven, Symphony No. 5, Chopin Nocturne).  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `namespace` | number |  | Optional MediaWiki namespace ID (0=works/main, 14=categories/composers).  |
| `continuation` | string |  | Opaque offset cursor from a previous call.  |

## Details

This API executes full-text searches across IMSLP music library pages, returning matched works, composer pages, and categories. It requires a text query string and supports optional pagination and namespace filters.

### Use cases

- Search for musical compositions by title, composer name, or opus number.
- Look up specific IMSLP category pages for composers or instruments using namespace filters.
- Locate IMSLP page titles and URLs to fetch full page content via other endpoints.
- Find score or audio recordings associated with specific works through text snippet matching.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/imslp/search-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Beethoven"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque offset cursor from a previous call. |
| `limit` | number | No | Results per page (default 20, max 100). |
| `namespace` | number | No | Optional MediaWiki namespace ID (0=works/main, 14=categories/composers). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `query` | string | Yes | Search query (e.g. Beethoven, Symphony No. 5, Chopin Nocturne). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "continuation": "20",
  "items": [
    {
      "namespace": 0,
      "size": 16268,
      "snippet": "|File Name 2=PMLP01406-Beethoven,_Ludwig_van-Werke_Breitkopf_Kalmus_Band_20_B127_Op_7_scan.pdf\n|File Name 3=PMLP1406-Beethoven,_L._van_-_4._Sonata_for_Piano_...",
      "timestamp": "2026-10-03T20:17:13Z",
      "title": "Piano Sonata No.4, Op.7 (Beethoven, Ludwig van)",
      "url": "https://imslp.org/wiki/Piano_Sonata_No.4,_Op.7_(Beethoven,_Ludwig_van)",
      "wordcount": 1972
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://imslp.org/api.php?action=query&list=search&srsearch=Beethoven&srlimit=20&sroffset=0&format=json",
  "total_hits": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `continuation` | An opaque string token used to fetch the next page of search results. |
| `items[].namespace` | The MediaWiki namespace ID of the matched page, such as 0 for main/works and 14 for categories. |
| `items[].size` | The total content size of the wiki page in bytes. |
| `items[].snippet` | A matching text excerpt from the page containing search terms, file names, or metadata. |
| `items[].timestamp` | The ISO 8601 UTC timestamp of the most recent edit to the page. |
| `items[].title` | The full title of the IMSLP wiki page, including work title and composer name. |
| `items[].url` | The canonical HTTPS web URL to view the page on IMSLP. |
| `items[].wordcount` | The total number of words on the matched page. |
| `limit` | The maximum number of items requested and returned per page. |
| `offset` | The zero-based index offset applied to the search results. |

### Notes

- Results can be paginated using either the `offset` parameter or the opaque `continuation` cursor string.
- The `limit` parameter defaults to 20 items per page and accepts up to a maximum of 100.
- Use the `namespace` parameter to restrict results, such as 0 for work pages or 14 for categories and composer listings.
- You can retrieve the full wikitext or HTML of matched results by passing `items[].title` to [imslp/get-page](get-page.md).
- Data comes from IMSLP Petrucci Music Library and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/imslp/search-pages.json`](../../../catalog/models/imslp/search-pages.json) · Store page: https://www.sandbase.ai/model/imslp/search-pages
