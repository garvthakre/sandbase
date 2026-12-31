# Internet Archive Text Details API: pricing, parameters and code examples

`internet-archive/get-text` · data API · Internet Archive · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/internet-archive.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=internet-archive%2Fget-text#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_text, or for a pasted archive.org/details/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=internet-archive%2Fget-text#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=internet-archive%2Fget-text#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "internet-archive/get-text", "identifier": "melody-maker-1966-0702", "include_text": false, "query": "Beatles"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('internet-archive/get-text', {'identifier': 'melody-maker-1966-0702', 'include_text': False, 'query': 'Beatles'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("internet-archive/get-text", {
  "identifier": "melody-maker-1966-0702",
  "include_text": false,
  "query": "Beatles"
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
	result, err := c.Run(ctx, "internet-archive/get-text", sandbase.Params{
		"identifier": "melody-maker-1966-0702",
		"include_text": false,
		"query": "Beatles",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/internet-archive/get-text` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | An archive.org/details/ID, /stream/ID/..., /download/ID/..., /embed/ID or /metadata/ID URL, used when identifier is absent.  |
| `file` | string |  | Basename of the OCR text file to read (FILE_djvu.txt) when the item has several, as search_text's file_basename reports it (spaces allowed); default the file named after the item, else the first. Pattern: ^[^/\\]+$.  |
| `page` | number |  | 0-based leaf index whose text to return (the leaf a match reports).  |
| `query` | string |  | Words or phrase to find inside the item; returns matches with leaf and position.  |
| `max_chars` | number |  | Cap on the full text length in characters; default 200,000. The output says when it was cut.  |
| `identifier` | string |  | archive.org item identifier, e.g. melody-maker-1966-0702.  |
| `include_text` | boolean |  | false skips the full OCR text download (useful with query or page). Default true.  |

## Details

This API retrieves metadata and text contents from an Internet Archive text item, such as a scanned book, magazine, or newspaper. It requires either an archive.org item identifier or a direct item URL. Users can extract the full OCR text, search inside the item for specific query terms, or fetch text from an individual page.

### Use cases

- Read the full OCR transcript of a public domain book or periodical issue.
- Search for specific keywords across restricted lending-library books to inspect matching paragraphs and their page positions.
- Extract plain OCR text from a single target page using a zero-based leaf index.
- Retrieve bibliographic metadata such as authors, publishers, subjects, and dates for cataloging.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/internet-archive/get-text" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"identifier": "melody-maker-1966-0702", "include_text": false, "query": "Beatles"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `file` | string | No | Basename of the OCR text file to read (FILE_djvu.txt) when the item has several, as search_text's file_basename reports it (spaces allowed); default the file named after the item, else the first. Pattern: ^[^/\\]+$. |
| `identifier` | string | No | archive.org item identifier, e.g. melody-maker-1966-0702. |
| `include_text` | boolean | No | false skips the full OCR text download (useful with query or page). Default true. |
| `max_chars` | number | No | Cap on the full text length in characters; default 200,000. The output says when it was cut. |
| `page` | number | No | 0-based leaf index whose text to return (the leaf a match reports). |
| `query` | string | No | Words or phrase to find inside the item; returns matches with leaf and position. |
| `url` | string | No | An archive.org/details/ID, /stream/ID/..., /download/ID/..., /embed/ID or /metadata/ID URL, used when identifier is absent. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "access_restricted": false,
  "collections": [
    "musicmagazinesmisc"
  ],
  "creators": [
    "Robson Vianna"
  ],
  "date": "2025-07-10",
  "description": "Bibliographic Classification and Historical Note: Bluesology and Elton John at the 1966 National Jazz and Blues FestivalBibliographic Reference (ABNT format)...",
  "file_basename": "Melody-Maker-1966-0702",
  "identifier": "melody-maker-1966-0702",
  "item_size_bytes": 17799638,
  "language": "eng",
  "match_count": 10,
  "matches": [
    {
      "leaf": 6,
      "region": {
        "bottom": 1337,
        "left": 135,
        "page_height": 3309,
        "page_width": 2482,
        "right": 401,
        "top": 1191
      },
      "text": "back this we can singer P recent attacks on the <em>Beatles</em>, Rolling Stones and Animals with an on- slaught that must have sent a shockwave roiling acro..."
    }
  ],
  "mediatype": "texts",
  "notice": "Internet Archive (archive.org). Its terms grant access to the collections for scholarship and research purposes only; licences are the uploaders' own declara...",
  "observed_at_ms": 1798333165093,
  "page": null,
  "page_text": null,
  "page_url": "https://archive.org/details/melody-maker-1966-0702?q=Beatles",
  "published_at": "2025-07-11 22:26:36",
  "publisher": null,
  "query": "Beatles",
  "search_indexed": true,
  "source_url": "https://archive.org/metadata/melody-maker-1966-0702",
  "subjects": [
    "eltonjohn"
  ],
  "text": null,
  "text_chars": null,
  "text_files": [
    {
      "file_basename": "Melody-Maker-1966-0702",
      "name": "Melody-Maker-1966-0702_djvu.txt",
      "private": false,
      "size_bytes": 68912
    }
  ],
  "text_truncated": false,
  "text_url": "https://archive.org/download/melody-maker-1966-0702/Melody-Maker-1966-0702_djvu.txt",
  "title": "Melody Maker 1966 0702"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `access_restricted` | Boolean flag indicating whether the item is restricted to lending-library access, which prevents full OCR text downloads. |
| `file_basename` | The root filename used for the item's associated OCR and document assets. |
| `match_count` | The total number of search query matches found across the pages of the item. |
| `matches[].leaf` | The 0-based index of the page or leaf where the search term match was found. |
| `matches[].region` | Bounding pixel coordinates (top, bottom, left, right) and page dimensions for the matched paragraph snippet. |
| `matches[].text` | The text snippet containing the match, with query terms highlighted inside <em> tags. |
| `text` | The full OCR text extracted from the document, or null if access is restricted or include_text is set to false. |
| `text_truncated` | Boolean flag indicating if the OCR text string was shortened due to the max_chars parameter limit. |
| `text_files[].size_bytes` | The file size in bytes of an available OCR text file. |

### Notes

- You can locate item identifiers using [internet-archive/search-text](search-text.md) before requesting full texts or specific pages.
- Restricted lending-library copies return null for full text, but still return search matches with page coordinates via query and single-page contents via page.
- The full text output is capped at 200,000 characters by default, which can be modified using the max_chars parameter, or skipped entirely by setting include_text to false.
- Data comes from Internet Archive and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/internet-archive/get-text.json`](../../../catalog/models/internet-archive/get-text.json) · Store page: https://www.sandbase.ai/model/internet-archive/get-text
