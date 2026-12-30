# Wikidata Fulltext Search API: pricing, parameters and code examples

`wikidata/fulltext-search` · data API · Wikidata · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wikidata.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wikidata%2Ffulltext-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Wikidata items using text keywords and statement operators. Get matching entity lists with text snippets, page IDs, and total hit counts.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Ffulltext-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wikidata%2Ffulltext-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wikidata/fulltext-search", "query": "haswbstatement:P31=Q4830453"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wikidata/fulltext-search', {'query': 'haswbstatement:P31=Q4830453'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wikidata/fulltext-search", {
  "query": "haswbstatement:P31=Q4830453"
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
	result, err := c.Run(ctx, "wikidata/fulltext-search", sandbase.Params{
		"query": "haswbstatement:P31=Q4830453",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wikidata/fulltext-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Hits per page, 1-100 (default 20).  |
| `query` | string | yes | CirrusSearch query; plain words, quoted phrases and keywords like `haswbstatement:P31=Q4830453`.  |
| `offset` | number |  | Zero-based offset: the `next_offset` of the previous page (default 0). CirrusSearch stops at 10000.  |

## Details

This API executes full-text CirrusSearch queries against Wikidata items in the main namespace, matching labels, aliases, and descriptions across all languages. It requires a query string that accepts plain keywords, quoted phrases, and structured Wikidata search operators. It returns a paginated list of matching entities with text snippets, page IDs, and the total hit count.

### Use cases

- Finding entities that match specific statements, such as businesses identified by `haswbstatement:P31=Q4830453`.
- Searching for items where terms appear in multilingual aliases or descriptions rather than just primary labels.
- Combining statement filters with keywords to locate specific types of entities, such as companies named after a given word.
- Determining the total number of Wikidata items that match a specific combination of properties and text terms.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wikidata/fulltext-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "haswbstatement:P31=Q4830453"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Hits per page, 1-100 (default 20). |
| `offset` | number | No | Zero-based offset: the `next_offset` of the previous page (default 0). CirrusSearch stops at 10000. |
| `query` | string | Yes | CirrusSearch query; plain words, quoted phrases and keywords like `haswbstatement:P31=Q4830453`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "next_offset": 20,
  "observed_at_ms": 1798437265599,
  "query": "haswbstatement:P31=Q4830453",
  "results": [
    {
      "id": "Q3519720",
      "page_id": 3351235,
      "snippet": "ഇന്ത്യൻ പോസ്റ്റൽ സർവീസ്\nभारतीय टपाल सेवा\nIndia Post\nಭಾರತೀಯ ಅಂಚೆ ಸೇವೆ\nஇந்திய அஞ்சல் துறை\nଭାରତୀୟ ଡାକ ସେବା\nభారతీయ తపాలా వ్యవస్థ\nভাৰতীয় ডাক\nIndian Postal",
      "title": null,
      "url": "https://www.wikidata.org/wiki/Q3519720"
    }
  ],
  "source_url": "https://www.wikidata.org/w/api.php?action=query&list=search&srsearch=haswbstatement%3AP31%3DQ4830453&srnamespace=0&srlimit=20&sroffset=0&srprop=snippet%7Ctit...",
  "total_hits": 285388
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of search results returned in the current page. |
| `next_offset` | The zero-based offset value to pass into the `offset` parameter for the next page of results. |
| `total_hits` | The total number of Wikidata items matching the query. |
| `results[].id` | The Wikidata entity identifier, beginning with Q followed by numeric digits. |
| `results[].page_id` | The numeric MediaWiki page ID corresponding to the entity page. |
| `results[].snippet` | A plain-text snippet of matched labels, aliases, and descriptions for the item. |
| `results[].url` | The canonical URL to the entity on Wikidata. |

### Notes

- Search queries accept plain text, quoted phrases, and CirrusSearch filters such as `haswbstatement:`, `inlabel:`, and `incaption:`.
- Pagination is controlled using `limit` (1 to 100, default 20) and `offset`, but CirrusSearch does not return results beyond an offset of 10,000.
- For simple name-to-identifier lookups that do not require statement filters or full-text snippets, use [wikidata/search-entities](search-entities.md).
- Data comes from Wikidata and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wikidata/fulltext-search.json`](../../../catalog/models/wikidata/fulltext-search.json) · Store page: https://www.sandbase.ai/model/wikidata/fulltext-search
