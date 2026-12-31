# Discogs Database Search API: pricing, parameters and code examples

`discogs/search` · data API · Discogs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/discogs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=discogs%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search the Discogs database for releases, masters, artists or labels by free text, artist, release title, track, label, catalog number or barcode, optionally narrowed by year, format, country, genre and style.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=discogs%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=discogs%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "discogs/search", "artist": "Radiohead"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('discogs/search', {'artist': 'Radiohead'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("discogs/search", {
  "artist": "Radiohead"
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
	result, err := c.Run(ctx, "discogs/search", sandbase.Params{
		"artist": "Radiohead",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/discogs/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Result page, 1-based.  |
| `type` | string |  | Restrict results to one record type. Omit for all types.  |
| `year` | string |  | Release year.  |
| `catno` | string |  | Catalog number as printed, e.g. `PB 41447` or `WARPLP92`.  |
| `genre` | string |  | Genre, e.g. `Electronic`, `Rock`, `Jazz`.  |
| `label` | string |  | Label name.  |
| `query` | string |  | Free-text query matched against artist, title, label and catalog number.  |
| `style` | string |  | Style, e.g. `Techno`, `Alternative Rock`.  |
| `track` | string |  | Track title.  |
| `artist` | string |  | Artist name.  |
| `format` | string |  | Format name, e.g. `Vinyl`, `CD`, `Cassette`, `LP`, `7"`.  |
| `barcode` | string |  | Barcode digits, e.g. `724355295323`.  |
| `country` | string |  | Country as Discogs spells it, e.g. `US`, `UK`, `Germany`, `Japan`.  |
| `per_page` | number |  | Results per page, 1 to 100.  |
| `release_title` | string |  | Release title.  |

## Details

This API searches the Discogs music database for releases, masters, artists, and labels. It accepts broad text searches or specific filters such as artist, release title, track name, catalog number, barcode, year, country, and format. Responses contain a paginated list of matching entries with core metadata, images, and resource IDs.

### Use cases

- Look up a release by its printed catalog number or barcode.
- Search for master releases by artist name to retrieve Discogs master IDs.
- Find physical formats and labels associated with specific album titles.
- Filter a musical artist's catalog by year, genre, or country of issue.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/discogs/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"artist": "Radiohead"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `artist` | string | No | Artist name. |
| `barcode` | string | No | Barcode digits, e.g. `724355295323`. |
| `catno` | string | No | Catalog number as printed, e.g. `PB 41447` or `WARPLP92`. |
| `country` | string | No | Country as Discogs spells it, e.g. `US`, `UK`, `Germany`, `Japan`. |
| `format` | string | No | Format name, e.g. `Vinyl`, `CD`, `Cassette`, `LP`, `7"`. |
| `genre` | string | No | Genre, e.g. `Electronic`, `Rock`, `Jazz`. |
| `label` | string | No | Label name. |
| `page` | number | No | Result page, 1-based. |
| `per_page` | number | No | Results per page, 1 to 100. |
| `query` | string | No | Free-text query matched against artist, title, label and catalog number. |
| `release_title` | string | No | Release title. |
| `style` | string | No | Style, e.g. `Techno`, `Alternative Rock`. |
| `track` | string | No | Track title. |
| `type` | string | No | Restrict results to one record type. Omit for all types. |
| `year` | string | No | Release year. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 25,
  "observed_at_ms": 1797262651091,
  "pagination": {
    "next_page": 2,
    "page": 1,
    "pages": 128,
    "per_page": 25,
    "total": 3186
  },
  "query": {
    "artist": "Radiohead",
    "barcode": null,
    "catno": null,
    "country": null,
    "format": null,
    "genre": null,
    "label": null,
    "query": null,
    "release_title": null,
    "style": null,
    "track": null,
    "type": null,
    "year": null
  },
  "results": [
    {
      "barcodes": null,
      "catno": "7243 8 55229 1 8",
      "community": {
        "have": null,
        "want": null
      },
      "country": null,
      "cover_image_url": null,
      "format_details": [
        {
          "descriptions": [
            "LP"
          ],
          "name": "Vinyl",
          "qty": null,
          "text": "Gatefold, First Pressing"
        }
      ],
      "formats": [
        "Vinyl"
      ],
      "genres": null,
      "id": 21491,
      "labels": [
        "Parlophone"
      ],
      "master_id": null,
      "master_url": null,
      "resource_url": null,
      "styles": null,
      "thumbnail_url": "https://i.discogs.com/2ZtrNVDAL-Zh1IZ6MtN95rPSJaGuckVqh9XiffNOSes/rs:fit/g:sm/q:40/h:300/w:300/czM6Ly9kaXNjb2dz/LWRhdGFiYXNlLWlt/YWdlcy9SLTQ5NTA3/OTgtMTM4ODY...",
      "title": "Radiohead - OK Computer",
      "type": "master",
      "url": "https://www.discogs.com/master/21491-Radiohead-OK-Computer",
      "year": 1997
    }
  ],
  "source_url": "https://www.discogs.com/search?artist=Radiohead&type=all&page=1&limit=25"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of results returned in the current page. |
| `pagination.page` | Current page number in the paginated result set. |
| `pagination.total` | Total number of records matching the query parameters. |
| `results[].id` | Unique Discogs identifier for the entry, passed to detail endpoints. |
| `results[].type` | The entity type of the result, such as master, release, artist, or label. |
| `results[].title` | Title of the entry, typically formatted as artist - title for releases and masters. |
| `results[].year` | Four-digit release year as an integer. |
| `results[].formats[]` | Media formats associated with the entry, such as Vinyl, CD, or LP. |
| `results[].labels[]` | Record labels credited on the release. |
| `results[].thumbnail_url` | Direct URL to a 300x300 pixel thumbnail image of the release cover. |

### Notes

- Pagination is configured via `page` (1-based) and `per_page` (accepts values between 1 and 100).
- Filter by specific entity kinds using the `type` parameter, or leave it omitted to search across all entity categories.
- Retrieve full metadata for specific results by passing `results[].id` to [discogs/release](release.md) or [discogs/master](master.md).
- Data comes from Discogs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/discogs/search.json`](../../../catalog/models/discogs/search.json) · Store page: https://www.sandbase.ai/model/discogs/search
