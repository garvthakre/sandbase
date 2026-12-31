# Internet Archive Text Search API: pricing, parameters and code examples

`internet-archive/search-text` · data API · Internet Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/internet-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=internet-archive%2Fsearch-text#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find where words or a phrase appear inside scanned texts: "Melody Maker interview 1995 Oasis", "a review of a 1966 album in music magazines", "a name in a 1920s newspaper".

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=internet-archive%2Fsearch-text#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=internet-archive%2Fsearch-text#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "internet-archive/search-text", "query": "Jimi Hendrix interview"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('internet-archive/search-text', {'query': 'Jimi Hendrix interview'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("internet-archive/search-text", {
  "query": "Jimi Hendrix interview"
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
	result, err := c.Run(ctx, "internet-archive/search-text", sandbase.Params{
		"query": "Jimi Hendrix interview",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/internet-archive/search-text` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Publication year of the item (meta_year).  |
| `limit` | number |  | Hits per page; default 20.  |
| `query` | string | yes | Words or a Lucene expression searched in the OCR text, e.g. "Melody Maker" interview 1995 or "Blur" AND meta_year:1995.  |
| `mediatype` | string |  | archive.org media type filter (meta_mediatype); default texts. Pattern: ^[A-Za-z]+$.  |
| `collection` | string |  | Collection identifier to search within (meta_collection), e.g. musicmagazines, magazine_rack, pub_melody-maker, americana, internetarchivebooks. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]*$.  |
| `continuation` | string |  | Cursor from a previous call (the next offset).  |

## Details

This API performs full-text OCR searches across digitized books, magazines, and newspapers hosted on the Internet Archive. It requires a search query supporting Lucene syntax and optionally accepts filters for collections, media type, publication year, and pagination parameters. Responses include matching document metadata, page numbers, text snippets with highlighted terms, and aggregate facet counts.

### Use cases

- Find specific interview quotes within historic music magazines like Melody Maker.
- Locate mentions of historical figures or events in digitized 1920s newspaper runs.
- Search within a specific book collection to locate references to particular scientific topics.
- Identify pages containing reviews of specific albums or books published in a given year.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/internet-archive/search-text" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"limit": 5, "query": "Jimi Hendrix interview"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `collection` | string | No | Collection identifier to search within (meta_collection), e.g. musicmagazines, magazine_rack, pub_melody-maker, americana, internetarchivebooks. Pattern: ^[A-Za-z0-9][A-Za-z0-9_.-]*$. |
| `continuation` | string | No | Cursor from a previous call (the next offset). |
| `limit` | number | No | Hits per page; default 20. |
| `mediatype` | string | No | archive.org media type filter (meta_mediatype); default texts. Pattern: ^[A-Za-z]+$. |
| `query` | string | Yes | Words or a Lucene expression searched in the OCR text, e.g. "Melody Maker" interview 1995 or "Blur" AND meta_year:1995. |
| `year` | number | No | Publication year of the item (meta_year). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "collection": null,
  "count": 5,
  "facets": {
    "collections": [
      {
        "count": 50,
        "value": "printdisabled"
      }
    ],
    "creators": [
      {
        "count": 7,
        "value": "neely, tim, 1961-"
      }
    ],
    "languages": [
      {
        "count": 67,
        "value": "English"
      }
    ],
    "mediatypes": [
      {
        "count": 84,
        "value": "texts"
      }
    ],
    "subjects": [
      {
        "count": 17,
        "value": "United States"
      }
    ],
    "years": [
      {
        "count": 5,
        "value": "2001"
      }
    ]
  },
  "lucene_query": "(Jimi Hendrix interview) AND meta_mediatype:texts",
  "mediatype": "texts",
  "notice": "Internet Archive (archive.org). Its terms grant access to the collections for scholarship and research purposes only; licences are the uploaders' own declara...",
  "observed_at_ms": 1798333178180,
  "offset": 0,
  "page_size": 5,
  "query": "Jimi Hendrix interview",
  "results": [
    {
      "access_restricted": true,
      "collections": [
        "internetarchivebooks"
      ],
      "creators": [
        "Obrecht, Jas, author"
      ],
      "date": "2018-01-01T00:00:00Z",
      "downloads": 117,
      "file_basename": "stonefreejimihen0000obre",
      "filename": "stonefreejimihen0000obre_hocr_searchtext.txt.gz",
      "identifier": "stonefreejimihen0000obre",
      "language": "English",
      "mediatype": "texts",
      "metadata_url": "https://archive.org/metadata/stonefreejimihen0000obre",
      "page": 266,
      "page_url": "https://archive.org/details/stonefreejimihen0000obre?q=Jimi+Hendrix+interview",
      "publisher": "Chapel Hill : The University of North Carolina Press",
      "score": 34.210823,
      "snippets": [
        "Stone free : <em>Jimi</em> Hendrix in London, September 1966-June 1967 / Jas Obrecht. Other titles: <em>Jimi</em> Hendrix in"
      ],
      "text_url": "https://archive.org/download/stonefreejimihen0000obre/stonefreejimihen0000obre_djvu.txt",
      "title": "Stone free : Jimi Hendrix in London, September 1966-June 1967",
      "year": 2018
    }
  ],
  "source_url": "https://be-api.us.archive.org/fts/v1/search?q=%28Jimi+Hendrix+interview%29+AND+meta_mediatype%3Atexts&size=5&from=0",
  "total": 84,
  "year": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of matching documents or pages found across the index. |
| `facets` | Aggregated counts of results broken down by collections, creators, languages, media types, subjects, and years. |
| `results[].identifier` | Unique item identifier used on archive.org and in downstream API endpoints. |
| `results[].page` | Specific scanned page number where the search matches occurred. |
| `results[].snippets` | Text excerpts containing the matched query terms wrapped in <em> tags. |
| `results[].text_url` | Direct URL to download the full OCR text file for the item. |
| `results[].access_restricted` | Boolean flag indicating whether the item is under lending restrictions that prevent full-text downloading. |
| `results[].score` | Calculated Lucene relevance score for the matching result. |

### Notes

- Queries support standard Lucene syntax, including quoted phrases, boolean operators (AND/OR/NOT), and field targets such as meta_title and meta_year.
- Pagination uses the continuation parameter as an offset cursor up to a depth of 10,000 results.
- Backend response latency typically ranges from 2 to 30 seconds per request.
- To retrieve raw page paragraphs or complete OCR content for a matched item, pass results[].identifier to [internet-archive/get-text](get-text.md).
- Data comes from Internet Archive and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/internet-archive/search-text.json`](../../../catalog/models/internet-archive/search-text.json) · Store page: https://www.sandbase.ai/model/internet-archive/search-text
