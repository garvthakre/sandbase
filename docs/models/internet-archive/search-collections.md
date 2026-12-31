# Internet Archive Collection Search API: pricing, parameters and code examples

`internet-archive/search-collections` · data API · Internet Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/internet-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=internet-archive%2Fsearch-collections#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover where recordings live: "field recordings collections", "old-time radio", "netlabels".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=internet-archive%2Fsearch-collections#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=internet-archive%2Fsearch-collections#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "internet-archive/search-collections", "query": "jazz"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('internet-archive/search-collections', {'query': 'jazz'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("internet-archive/search-collections", {
  "query": "jazz"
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
	result, err := c.Run(ctx, "internet-archive/search-collections", sandbase.Params{
		"query": "jazz",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/internet-archive/search-collections` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `sort` | string |  | relevance, downloads (most downloaded), newest or oldest (by recording date), recently_added or title; default downloads.  |
| `limit` | number |  | Results per page; default 20.  |
| `query` | string | yes | Words to search collection titles and descriptions.  |
| `continuation` | string |  | Cursor from a previous call.  |

## Details

This API searches Internet Archive audio and etree collections using text keywords. It returns matching collection metadata including unique identifiers, titles, descriptions, item counts, and download statistics based on your query terms.

### Use cases

- Locate curated archives of historical recordings such as 78rpm records or old-time radio shows.
- Find netlabel and community audio collections relevant to a specific music genre.
- Retrieve collection identifiers to narrow down subsequent track searches in the audio catalog.
- Identify high-traffic sound archives based on total download counts and repository item sizes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/internet-archive/search-collections" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 5, "query": "jazz"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Cursor from a previous call. |
| `limit` | number | No | Results per page; default 20. |
| `query` | string | Yes | Words to search collection titles and descriptions. |
| `sort` | string | No | relevance, downloads (most downloaded), newest or oldest (by recording date), recently_added or title; default downloads. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 5,
  "notice": "Internet Archive (archive.org). Its terms grant access to the collections for scholarship and research purposes only; licences are the uploaders' own declara...",
  "observed_at_ms": 1798333164908,
  "page": 1,
  "page_size": 5,
  "query": "jazz",
  "results": [
    {
      "description": "You are invited to view or upload audios to the Community collection. These thousands of recordings were all contributed by Archive users and community membe...",
      "downloads": 7530716474,
      "identifier": "opensource_audio",
      "item_count": 3088933,
      "license": null,
      "page_url": "https://archive.org/details/opensource_audio",
      "parent_collections": [
        "audio"
      ],
      "title": "Community Audio"
    }
  ],
  "sort": "downloads",
  "source_url": "https://archive.org/advancedsearch.php?q=%28jazz%29+AND+mediatype%3Acollection+AND+%28collection%3Aaudio*+OR+collection%3Aetree%29&fl%5B%5D=identifier&fl%5B%...",
  "total": 333
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of collection items returned in the current response page. |
| `total` | The total number of collections matching the search query across all pages. |
| `results[].identifier` | The unique Internet Archive string identifier for the collection. |
| `results[].title` | The display name or title of the audio collection. |
| `results[].description` | A text summary describing the contents, source, and scope of the collection. |
| `results[].item_count` | The total number of individual media items contained within the collection. |
| `results[].downloads` | The lifetime download count accumulated across the collection's items. |
| `results[].parent_collections[]` | A list of identifier strings representing the parent collections that house this collection. |
| `results[].page_url` | The full HTTPS URL pointing to the collection's landing page on archive.org. |

### Notes

- Results can be sorted by relevance, downloads, newest, oldest, recently_added, or title, defaulting to downloads.
- Pass a `continuation` token from a previous response to paginate through large result sets.
- You can pass the returned `identifier` into the collection filter of [internet-archive/search-audio](search-audio.md) to search for specific recordings inside that collection.
- Data comes from Internet Archive and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/internet-archive/search-collections.json`](../../../catalog/models/internet-archive/search-collections.json) · Store page: https://www.sandbase.ai/model/internet-archive/search-collections
