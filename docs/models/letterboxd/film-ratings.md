# Letterboxd Film Ratings API: pricing, parameters and code examples

`letterboxd/film-ratings` · data API · Letterboxd · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/letterboxd.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=letterboxd%2Ffilm-ratings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass `film` as a slug (parasite-2019), a Letterboxd film URL or a boxd.it link.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Ffilm-ratings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=letterboxd%2Ffilm-ratings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "letterboxd/film-ratings", "film": "parasite-2019"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('letterboxd/film-ratings', {'film': 'parasite-2019'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("letterboxd/film-ratings", {
  "film": "parasite-2019"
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
	result, err := c.Run(ctx, "letterboxd/film-ratings", sandbase.Params{
		"film": "parasite-2019",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/letterboxd/film-ratings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `film` | string | yes | Film slug, Letterboxd film URL or boxd.it link.  |

## Details

This API returns rating metrics and community engagement statistics for a single film, including its weighted average, rating count, ten half-star distribution buckets, and member counts for watches, likes, and list appearances. It requires a single film identifier passed as a slug, full Letterboxd URL, or short link. It provides a lightweight alternative to full metadata endpoints when only score distributions and popularity stats are needed.

### Use cases

- Plotting a film's half-star rating distribution histogram.
- Displaying community engagement numbers such as total watches, likes, and list inclusions.
- Checking a movie's current ranking position in the Letterboxd Top 500 list.
- Retrieving quick score summaries without fetching complete cast, crew, and film metadata.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/letterboxd/film-ratings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"film": "parasite-2019"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `film` | string | Yes | Film slug, Letterboxd film URL or boxd.it link. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "histogram": [
    {
      "count": 5966,
      "label": "half-★",
      "percent": 0,
      "stars": 0.5
    }
  ],
  "lid": "hTha",
  "observed_at_ms": 1798478112580,
  "rating_count": 6181521,
  "slug": "parasite-2019",
  "stats": {
    "likes": 4067911,
    "lists": 919385,
    "top_500_position": 17,
    "watched": 7982129
  },
  "url": "https://letterboxd.com/film/parasite-2019/",
  "weighted_average": 4.51
}
```

### Response fields

| Field | Meaning |
|---|---|
| `weighted_average` | Letterboxd's weighted average rating score on a 0.5 to 5.0 scale, or null if unrated. |
| `rating_count` | Total number of member ratings recorded for the film. |
| `histogram[].stars` | The star rating value represented by this bucket, in increments of 0.5. |
| `histogram[].count` | Total number of user ratings recorded in this specific star bucket. |
| `stats.watched` | Total number of members who marked the film as watched. |
| `stats.likes` | Total number of members who liked the film. |
| `stats.lists` | Total number of user lists that include this film. |
| `stats.top_500_position` | Integer ranking position in the Letterboxd Top 500, or null/omitted if unranked. |
| `observed_at_ms` | Unix timestamp in milliseconds when the rating data was captured. |

### Notes

- The film parameter accepts a standard slug (e.g. parasite-2019), a full Letterboxd film URL, or a boxd.it short link.
- Unrated or newly listed films return an empty histogram array and a null weighted_average.
- To retrieve full cast, crew, synopsis, and metadata alongside the film, use [letterboxd/film](film.md).
- To fetch metrics for multiple titles in a single query, refer to [letterboxd/ratings-bulk](ratings-bulk.md).
- Data comes from Letterboxd and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/letterboxd/film-ratings.json`](../../../catalog/models/letterboxd/film-ratings.json) · Store page: https://www.sandbase.ai/model/letterboxd/film-ratings
