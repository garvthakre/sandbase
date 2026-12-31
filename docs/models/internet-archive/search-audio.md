# Internet Archive Audio Search API: pricing, parameters and code examples

`internet-archive/search-audio` · data API · Internet Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/internet-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=internet-archive%2Fsearch-audio#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find recordings on archive.org: "CC-BY field recordings of rain from radio aporee", "public-domain 78rpm jazz", "live recordings of a band".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=internet-archive%2Fsearch-audio#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=internet-archive%2Fsearch-audio#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "internet-archive/search-audio", "collection": "radio-aporee-maps", "limit": 5, "query": "rain"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('internet-archive/search-audio', {'collection': 'radio-aporee-maps', 'limit': 5, 'query': 'rain'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("internet-archive/search-audio", {
  "collection": "radio-aporee-maps",
  "limit": 5,
  "query": "rain"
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
	result, err := c.Run(ctx, "internet-archive/search-audio", sandbase.Params{
		"collection": "radio-aporee-maps",
		"limit": 5,
		"query": "rain",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/internet-archive/search-audio` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An archive.org/search?query=... or advancedsearch.php?q=... URL, used when query is absent.  |
| `sort` | string |  | relevance, downloads (most downloaded), newest or oldest (by recording date), recently_added or title; default relevance with a query, downloads without.  |
| `limit` | number |  | Results per page; default 20.  |
| `query` | string |  | Words to search, or an Advanced Search expression such as subject:rain AND date:[2010 TO 2015].  |
| `license` | array |  | Keep only items declaring one of these licences.  |
| `collection` | string |  | Collection identifier to search within, e.g. radio-aporee-maps, 78rpm, etree, opensource_audio. Without query, lists the collection. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]*$.  |
| `continuation` | string |  | Cursor from a previous call.  |
| `commercial_use` | boolean |  | true keeps only items with a declared licence that is not NC. Items with no licence are dropped because their rights are unknown. false applies no filter.  |

## Details

The Internet Archive Search Audio API searches audio items and live concert recordings across collections on archive.org. It accepts search keywords, Lucene-formatted query expressions, or pre-existing archive.org search URLs, with options to filter by collection identifier and license type. Each result provides core metadata including item identifiers, creator details, download counts, and direct embed and metadata URLs.

### Use cases

- Locate Creative Commons field recordings of nature sounds within the radio-aporee-maps collection.
- Search for public-domain 78rpm digitized music records by genre, year, or title.
- Find live band recordings from the Live Music Archive by artist name and sort by total downloads.
- Retrieve commercially usable audio tracks filtered by explicit CC license flags.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/internet-archive/search-audio" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"collection": "radio-aporee-maps", "limit": 5, "query": "rain"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `collection` | string | No | Collection identifier to search within, e.g. radio-aporee-maps, 78rpm, etree, opensource_audio. Without query, lists the collection. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]*$. |
| `commercial_use` | boolean | No | true keeps only items with a declared licence that is not NC. Items with no licence are dropped because their rights are unknown. false applies no filter. |
| `continuation` | string | No | Cursor from a previous call. |
| `license` | array<string> | No | Keep only items declaring one of these licences. |
| `limit` | number | No | Results per page; default 20. |
| `query` | string | No | Words to search, or an Advanced Search expression such as subject:rain AND date:[2010 TO 2015]. |
| `sort` | string | No | relevance, downloads (most downloaded), newest or oldest (by recording date), recently_added or title; default relevance with a query, downloads without. |
| `url` | string | No | An archive.org/search?query=... or advancedsearch.php?q=... URL, used when query is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collection": "radio-aporee-maps",
  "count": 5,
  "filters": {
    "commercial_use": false,
    "license": []
  },
  "lucene_query": "(rain) AND collection:(radio-aporee-maps) AND mediatype:(audio OR etree)",
  "notice": "Internet Archive (archive.org). Its terms grant access to the collections for scholarship and research purposes only; licences are the uploaders' own declara...",
  "observed_at_ms": 1798333164771,
  "page": 1,
  "page_size": 5,
  "query": "rain",
  "results": [
    {
      "attribution": "\"kyoto - scent of rain and honeyed old wood\" by OR poiesis, licensed under CC BY-SA 3.0 (http://creativecommons.org/licenses/by-sa/3.0/). Internet Archive: h...",
      "collections": [
        "radio-aporee-maps"
      ],
      "creators": [
        "OR poiesis"
      ],
      "date": "2014-10-31T20:21:00Z",
      "description": null,
      "downloads": 127,
      "embed_url": "https://archive.org/embed/aporee_25566_29616",
      "formats": [
        "Ogg Vorbis"
      ],
      "identifier": "aporee_25566_29616",
      "item_size_bytes": 10112607,
      "language": null,
      "license": {
        "attribution_required": true,
        "code": "by-sa",
        "commercial_use": true,
        "modification_allowed": true,
        "name": "CC BY-SA 3.0",
        "non_commercial": false,
        "url": "http://creativecommons.org/licenses/by-sa/3.0/",
        "version": "3.0"
      },
      "mediatype": "audio",
      "metadata_url": "https://archive.org/metadata/aporee_25566_29616",
      "page_url": "https://archive.org/details/aporee_25566_29616",
      "published_at": "2014-11-01T11:05:34Z",
      "rights": null,
      "subjects": [
        "field recording"
      ],
      "title": "kyoto - scent of rain and honeyed old wood"
    }
  ],
  "sort": "relevance",
  "source_url": "https://archive.org/advancedsearch.php?q=%28rain%29+AND+collection%3A%28radio-aporee-maps%29+AND+mediatype%3A%28audio+OR+etree%29&fl%5B%5D=identifier&fl%5B%5...",
  "total": 2098
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | The total number of audio items matching the query criteria across the Internet Archive. |
| `results[].identifier` | The unique Internet Archive item identifier used to retrieve metadata, player embeds, and specific audio files. |
| `results[].title` | The display title of the recorded audio item as a plain string. |
| `results[].creators` | An array of artist, author, or creator names credited for the recording. |
| `results[].downloads` | The lifetime download and listen count recorded for the item on archive.org. |
| `results[].item_size_bytes` | The total storage footprint of all associated files for the item, expressed in bytes. |
| `results[].license.commercial_use` | A boolean indicating whether the item's declared license permits commercial use. |
| `results[].embed_url` | A web URL pointing to the playable HTML embed widget for the audio item. |
| `results[].formats` | A list of available file formats for the item, such as VBR MP3, Ogg Vorbis, or PNG. |

### Notes

- To obtain direct media download URLs and file durations for an item, pass its identifier to the [internet-archive/get-audio](get-audio.md) API.
- To locate valid collection identifiers for the collection parameter, query the [internet-archive/search-collections](search-collections.md) API.
- When commercial_use is set to true, items lacking a declared license are dropped from results because their rights status cannot be verified.
- Results support cursor-based pagination using the continuation string, up to an index depth of 10,000 items.
- Data comes from Internet Archive and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/internet-archive/search-audio.json`](../../../catalog/models/internet-archive/search-audio.json) · Store page: https://www.sandbase.ai/model/internet-archive/search-audio
