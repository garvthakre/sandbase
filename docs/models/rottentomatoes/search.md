# Rotten Tomatoes Title Search API: pricing, parameters and code examples

`rottentomatoes/search` · data API · Rotten Tomatoes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rotten-tomatoes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rottentomatoes%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to find a title's path when you only have its name, or to compare scores of same-named titles; for full scores, consensus and details pass the path to title.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rottentomatoes%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rottentomatoes%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rottentomatoes/search", "query": "dune"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rottentomatoes/search', {'query': 'dune'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rottentomatoes/search", {
  "query": "dune"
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
	result, err := c.Run(ctx, "rottentomatoes/search", sandbase.Params{
		"query": "dune",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rottentomatoes/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page, default 1.  |
| `type` | string |  | all (default), movie or tv (series).  |
| `limit` | number |  | Results per page, default 10.  |
| `query` | string | yes | Title words, as in the site's search box; the index also matches alternate titles.  |

## Details

This API queries the Rotten Tomatoes search index to return matching movies and TV series based on title keywords. It accepts query strings along with optional filters for media type and pagination settings, providing high-level metadata, scores, and site paths for each match.

### Use cases

- Look up a movie or TV show's unique URL path using only its common title.
- Compare Tomatometer and Popcornmeter scores across reboots, sequels, or same-named titles.
- Filter title searches specifically to either movies or television series.
- Retrieve basic title metadata including release year, runtime, directors, and primary cast.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rottentomatoes/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "dune"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Results per page, default 10. |
| `page` | number | No | 1-based page, default 1. |
| `query` | string | Yes | Title words, as in the site's search box; the index also matches alternate titles. |
| `type` | string | No | all (default), movie or tv (series). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": 2,
  "observed_at_ms": 1798475432204,
  "page": 1,
  "query": "dune",
  "results": [
    {
      "cast": [
        "Timothée Chalamet"
      ],
      "certified_fresh": true,
      "content_rating": "PG-13",
      "description": "\"Dune: Part Two\" will explore the mythic journey of Paul Atreides as he unites with Chani and the Fremen while on a warpath of revenge against the conspirato...",
      "directors": [
        "Denis Villeneuve"
      ],
      "ems_id": "cecd223d-a20d-3268-bbef-9a4c847c673d",
      "genres": [
        "Sci-Fi"
      ],
      "path": "m/dune_part_two",
      "popcornmeter": 95,
      "poster_url": "https://resizing.flixster.com/PgHhmCKS3hR6GUsVNlC-vZ9d90I=/ems.cHJkLWVtcy1hc3NldHMvbW92aWVzLzZhOTA0OTIzLTEwNDctNDhkNS1iNTc3LTY3MjBmNDc5OGU1Mi5qcGc=",
      "runtime_minutes": 166,
      "title": "Dune: Part Two",
      "tomatometer": 92,
      "type": "movie",
      "url": "https://www.rottentomatoes.com/m/dune_part_two",
      "verified_hot": true,
      "year": 2024
    }
  ],
  "total": 10142,
  "type": "all"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `query` | The search term submitted in the request. |
| `page` | The current 1-based page number of the returned results. |
| `next_page` | The subsequent page number, or null if there are no additional pages. |
| `total` | The total number of matching entries found across the index. |
| `results[].title` | The official title of the movie or series. |
| `results[].type` | The media classification, such as 'movie' or 'tv'. |
| `results[].path` | The relative Rotten Tomatoes path used to identify the entity in endpoints like [rottentomatoes/title](title.md). |
| `results[].tomatometer` | The percentage score representing positive professional critic reviews. |
| `results[].popcornmeter` | The percentage score representing positive audience reviews. |
| `results[].runtime_minutes` | The total duration of the title in minutes. |

### Notes

- The `limit` parameter supports between 1 and 50 results per page, with index coverage up to the first 1,000 matches.
- If a search term yields no matches, the endpoint returns an empty `results` array with a `no_results` warning.
- TV search entries represent entire series; append season suffixes like `/s01` to `path` when requesting season details via [rottentomatoes/title](title.md) or [rottentomatoes/reviews](reviews.md).
- Data comes from Rotten Tomatoes and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rottentomatoes/search.json`](../../../catalog/models/rottentomatoes/search.json) · Store page: https://www.sandbase.ai/model/rottentomatoes/search
