# Rotten Tomatoes Scores Bulk API: pricing, parameters and code examples

`rottentomatoes/scores-bulk` · data API · Rotten Tomatoes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rotten-tomatoes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rottentomatoes%2Fscores-bulk#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for lists of titles, such as a filmography or a watchlist; pass URLs or paths from search or browse.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rottentomatoes%2Fscores-bulk#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rottentomatoes%2Fscores-bulk#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rottentomatoes/scores-bulk", "titles": ["m/dune_part_two", "m/shawshank_redemption"]}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rottentomatoes/scores-bulk', {'titles': ['m/dune_part_two', 'm/shawshank_redemption']})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rottentomatoes/scores-bulk", {
  "titles": [
    "m/dune_part_two",
    "m/shawshank_redemption"
  ]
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
	result, err := c.Run(ctx, "rottentomatoes/scores-bulk", sandbase.Params{
		"titles": []any{"m/dune_part_two", "m/shawshank_redemption"},
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rottentomatoes/scores-bulk` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `titles` | array | yes | Up to 20 rottentomatoes.com title URLs or site paths (m/<slug>, tv/<slug>, tv/<slug>/s01), in any mix.  |

## Details

This API retrieves Tomatometer scores, Top Critics scores, Popcornmeter audience ratings, and critics consensus summaries for up to 20 movies, TV series, or seasons in a single call. It requires an array of Rotten Tomatoes URLs or path slugs as input. The response outputs results in the same order as requested, returning individual item errors without failing the batch.

### Use cases

- Populating ratings and score badges for a user's movie watchlist.
- Displaying critic and audience reception across an actor's or director's filmography.
- Comparing ratings across multiple seasons of a TV show in a single request.
- Enriching search or catalog listings retrieved from [rottentomatoes/search](search.md) with score data.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rottentomatoes/scores-bulk" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"titles": ["m/dune_part_two", "m/shawshank_redemption"]}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `titles` | array<string> | Yes | Up to 20 rottentomatoes.com title URLs or site paths (m/<slug>, tv/<slug>, tv/<slug>/s01), in any mix. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 2,
  "found": 2,
  "items": [
    {
      "critics_consensus": "Visually thrilling and narratively epic, Dune: Part Two continues Denis Villeneuve's adaptation of the beloved sci-fi series in spectacular form.",
      "error": null,
      "input": "m/dune_part_two",
      "path": "m/dune_part_two",
      "popcornmeter": {
        "average_rating": 4.6,
        "rating_count": "25,000+ Ratings",
        "score_percent": 92,
        "sentiment": "positive",
        "verified_hot": true
      },
      "title": "Dune: Part Two",
      "tomatometer": {
        "average_rating": 8.4,
        "certified_fresh": true,
        "fresh_count": 430,
        "review_count": 467,
        "rotten_count": 37,
        "score_percent": 92,
        "sentiment": "positive"
      },
      "top_critics": {
        "average_rating": null,
        "certified_fresh": true,
        "fresh_count": 68,
        "review_count": 78,
        "rotten_count": 10,
        "score_percent": 87,
        "sentiment": "positive"
      },
      "type": "movie",
      "url": "https://www.rottentomatoes.com/m/dune_part_two",
      "year": 2024
    }
  ],
  "observed_at_ms": 1798478124198
}
```

### Response fields

| Field | Meaning |
|---|---|
| `items[].critics_consensus` | The editorial summary text describing the critical consensus for the title. |
| `items[].error` | Error code string if title retrieval failed (such as not_found or invalid_input), otherwise null. |
| `items[].popcornmeter.score_percent` | The audience score as an integer percentage from 0 to 100. |
| `items[].popcornmeter.rating_count` | The formatted text representing the count of audience ratings submitted, such as '25,000+ Ratings'. |
| `items[].tomatometer.average_rating` | The mean critic rating on a 10-point scale, or null if not available. |
| `items[].tomatometer.certified_fresh` | Boolean flag indicating whether the title has achieved Certified Fresh status. |
| `items[].tomatometer.score_percent` | The Tomatometer score representing the percentage of positive reviews across all critics. |
| `items[].top_critics.fresh_count` | The total number of positive reviews written by designated Top Critics. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the score data was gathered. |

### Notes

- Accepts up to 20 titles per request using either full URLs or relative path slugs (such as 'm/dune_part_two', 'tv/the_bear', or 'tv/the_bear/s01').
- Results in items[] mirror the order of the input array; single failed lookups populate items[].error without failing the whole request.
- For complete cast lists, trailers, and metadata on an individual title, use [rottentomatoes/title](title.md).
- Data comes from Rotten Tomatoes and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rottentomatoes/scores-bulk.json`](../../../catalog/models/rottentomatoes/scores-bulk.json) · Store page: https://www.sandbase.ai/model/rottentomatoes/scores-bulk
