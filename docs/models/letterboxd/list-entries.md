# Letterboxd User List Entries API: pricing, parameters and code examples

`letterboxd/list-entries` · data API · Letterboxd · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/letterboxd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=letterboxd%2Flist-entries#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass a list `url` (as returned by lists[].url, /detail/ and /page/n/ suffixes tolerated) or `owner` + `slug`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Flist-entries#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Flist-entries#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "letterboxd/list-entries", "url": "https://letterboxd.com/dave/list/imdb-top-250/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('letterboxd/list-entries', {'url': 'https://letterboxd.com/dave/list/imdb-top-250/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("letterboxd/list-entries", {
  "url": "https://letterboxd.com/dave/list/imdb-top-250/"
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
	result, err := c.Run(ctx, "letterboxd/list-entries", sandbase.Params{
		"url": "https://letterboxd.com/dave/list/imdb-top-250/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/letterboxd/list-entries` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | List page URL, https://letterboxd.com/<owner>/list/<slug>/.  |
| `page` | number |  | Page.  |
| `slug` | string |  | List slug as it appears in the list URL. Pattern: ^[a-z0-9-]+$.  |
| `owner` | string |  | Owner's member handle as it appears in the list URL.  |

## Details

This API retrieves metadata and film entries from a public Letterboxd list at 100 items per page. It requires either the full list `url` or a combination of the list owner's `owner` handle and list `slug`. It returns list details such as likes, clones, and ranking status, alongside entry-level data including film identifiers, ranks, owner ratings, and notes.

### Use cases

- Export the ordered contents of a curated or ranked film list.
- Track list popularity metrics including total like counts and clone counts over time.
- Analyze an individual user's per-film ratings and personal notes across a custom list.
- Collect film slugs and IDs from popular community lists for catalog matching.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/letterboxd/list-entries" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://letterboxd.com/dave/list/imdb-top-250/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `owner` | string | No | Owner's member handle as it appears in the list URL. |
| `page` | number | No | Page. |
| `slug` | string | No | List slug as it appears in the list URL. Pattern: ^[a-z0-9-]+$. |
| `url` | string | No | List page URL, https://letterboxd.com/<owner>/list/<slug>/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "clone_count": 1572,
  "description": "IMDB's top 250 list: loved by some, hated by others. Of course you can argue about the order of movies and the presence or absence of certain titles. Fact re...",
  "entries": [
    {
      "entry_id": "2856210121",
      "film_id": "51778",
      "lid": "2aHi",
      "name": "The Shawshank Redemption",
      "notes": null,
      "notes_truncated": false,
      "owner_rating": 4.5,
      "rank": 1,
      "slug": "the-shawshank-redemption",
      "url": "https://letterboxd.com/film/the-shawshank-redemption/",
      "year": 1994
    }
  ],
  "lid": "7jLA",
  "like_count": 94506,
  "list_id": "174428",
  "name": "IMDb Top 250",
  "next_page": 2,
  "observed_at_ms": 1798478120585,
  "owner": {
    "display_name": "Dave Vis",
    "handle": "dave",
    "url": "https://letterboxd.com/dave/"
  },
  "owner_handle": "dave",
  "page": 1,
  "published_at": "2013-08-13T07:54:58.116Z",
  "ranked": true,
  "short_url": "https://boxd.it/7jLA",
  "slug": "imdb-top-250",
  "updated_at": "2026-12-21T13:07:46.506Z",
  "url": "https://letterboxd.com/dave/list/imdb-top-250/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `list_id` | The unique internal numerical identifier for the list. |
| `ranked` | A boolean indicating whether the list items are ordered by rank. |
| `like_count` | The total number of user likes the list has received. |
| `clone_count` | The total number of times other users have cloned the list. |
| `next_page` | The integer page number for the subsequent batch of entries, or null if on the final page. |
| `entries[].rank` | The numeric position of the film in the list, which is null on unranked lists. |
| `entries[].film_id` | The internal numerical identifier for the film. |
| `entries[].owner_rating` | The list owner's rating for the film on a 0.5 to 5.0 scale, or null if unrated. |
| `entries[].notes` | Text notes added by the list owner specifically for this entry, or null if omitted. |
| `owner.handle` | The unique username handle of the list's creator. |

### Notes

- You can identify lists using either the `url` string (suffixes like `/detail/` and `/page/n/` are handled automatically) or both `owner` and `slug`.
- Each page contains up to 100 entries; navigate multi-page lists by passing the integer from `next_page` into the `page` parameter.
- List comment threads and total comment counts are not returned by this endpoint.
- To discover public list URLs for a given profile or topic, query [letterboxd/lists](lists.md), or retrieve individual film details using [letterboxd/film](film.md).
- Data comes from Letterboxd and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/letterboxd/list-entries.json`](../../../catalog/models/letterboxd/list-entries.json) · Store page: https://www.sandbase.ai/model/letterboxd/list-entries
