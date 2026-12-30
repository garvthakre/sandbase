# Fandom Wikis Search Pages API: pricing, parameters and code examples

`fandom/search-pages` · data API · Fandom Wikis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fandom-wikis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fandom%2Fsearch-pages#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Search Fandom community wiki articles by keyword. Retrieve matching page titles, IDs, URLs, and text metrics using a target wiki and query string.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fandom%2Fsearch-pages#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fandom%2Fsearch-pages#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fandom/search-pages", "query": "Tatooine", "wiki": "starwars"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fandom/search-pages', {'query': 'Tatooine', 'wiki': 'starwars'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fandom/search-pages", {
  "query": "Tatooine",
  "wiki": "starwars"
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
	result, err := c.Run(ctx, "fandom/search-pages", sandbase.Params{
		"query": "Tatooine",
		"wiki": "starwars",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fandom/search-pages` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `wiki` | string | yes | Fandom wiki subdomain or URL.  |
| `limit` | number |  | Limit.  |
| `query` | string | yes | Query.  |
| `offset` | number |  | Offset.  |
| `continuation` | string |  | Continuation.  |

## Details

This API performs full-text search across article pages on a specified Fandom community wiki. It requires the target wiki subdomain or URL and a search query string, returning matched page titles, IDs, URLs, and text metrics. Results support offset and continuation-based pagination.

### Use cases

- Locate relevant article URLs and page IDs for a specific subject within a Fandom community.
- Discover alternative or sub-topic page titles matching a keyword, such as distinct lore variants or related entities.
- Filter and rank wiki entries by content length or word count to prioritize comprehensive articles.
- Retrieve article identifiers to feed downstream page content lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fandom/search-pages" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "Tatooine", "wiki": "starwars"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Continuation. |
| `limit` | number | No | Limit. |
| `offset` | number | No | Offset. |
| `query` | string | Yes | Query. |
| `wiki` | string | Yes | Fandom wiki subdomain or URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "namespace": 0,
      "page_id": 47,
      "size": 153580,
      "snippet": null,
      "timestamp": "2026-12-11T05:50:30Z",
      "title": "Tatooine/Legends",
      "url": "https://starwars.fandom.com/wiki/Tatooine%2FLegends",
      "word_count": 22446
    }
  ],
  "limit": 10,
  "offset": 0,
  "query": "Tatooine",
  "source_url": "https://starwars.fandom.com/api.php?action=query&list=search&srsearch=Tatooine&srlimit=10&sroffset=0&format=json&formatversion=2",
  "total_hits": null,
  "wiki": "starwars"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search results returned in the current response. |
| `items[].page_id` | Unique numeric identifier for the wiki page. |
| `items[].title` | The display title of the matched wiki page. |
| `items[].url` | The full canonical HTTPS URL to the article on Fandom. |
| `items[].size` | The article size in bytes. |
| `items[].word_count` | The approximate number of words contained in the page. |
| `items[].timestamp` | ISO 8601 UTC timestamp of the most recent revision to the page. |
| `items[].namespace` | MediaWiki namespace number for the page (0 indicates standard content articles). |
| `source_url` | The underlying MediaWiki API query URL executed against the wiki. |

### Notes

- The `wiki` parameter accepts either a simple subdomain string (e.g., `starwars`) or a full URL.
- Pagination can be controlled using the `offset` and `limit` numeric parameters, or by passing the `continuation` token.
- You can fetch the full text or metadata of a discovered page using [fandom/get-page](get-page.md).
- Data comes from Fandom Wikis and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fandom/search-pages.json`](../../../catalog/models/fandom/search-pages.json) · Store page: https://www.sandbase.ai/model/fandom/search-pages
