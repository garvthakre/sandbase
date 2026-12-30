# Rotten Tomatoes Reviews API: pricing, parameters and code examples

`rottentomatoes/reviews` · data API · Rotten Tomatoes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/rotten-tomatoes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=rottentomatoes%2Freviews#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use to see what critics and audiences said; for scores and counts use title.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=rottentomatoes%2Freviews#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=rottentomatoes%2Freviews#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "rottentomatoes/reviews", "path": "m/dune_part_two"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('rottentomatoes/reviews', {'path': 'm/dune_part_two'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("rottentomatoes/reviews", {
  "path": "m/dune_part_two"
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
	result, err := c.Run(ctx, "rottentomatoes/reviews", sandbase.Params{
		"path": "m/dune_part_two",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/rottentomatoes/reviews` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A rottentomatoes.com movie, TV series or TV season URL; sub-pages such as /reviews or /cast-and-crew resolve to their title. Pattern: ^https?://(www\.)?rottentomatoes\.com/(m\|tv)/.  |
| `path` | string |  | Site path of the title: m/<slug> for a movie, tv/<slug> for a TV series, tv/<slug>/s01 for a TV season. search, browse and title return it as path. Pattern: ^/?(m\|tv)/[a-z0-9_-]+(/s[0-9]{2,3}(\.[1-9][0-9]*)?)?/?$.  |

## Details

The Rotten Tomatoes Reviews API returns recent critic and audience review quotes along with the official critics and audience consensus summaries for a movie or TV season. Requests require either a Rotten Tomatoes site path (such as `m/dune_part_two` or `tv/<slug>/s01`) or a full title URL.

### Use cases

- Displaying recent critic quotes and verified audience reviews on entertainment detail pages.
- Extracting critical and audience consensus summaries for catalog indexing or recommendation engines.
- Performing sentiment analysis on recent user and critic commentary for newly released media.
- Showing publication names and audience star ratings alongside movie and TV season listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/rottentomatoes/reviews" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "m/dune_part_two"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `path` | string | No | Site path of the title: m/<slug> for a movie, tv/<slug> for a TV series, tv/<slug>/s01 for a TV season. search, browse and title return it as path. Pattern: ^/?(m/tv)/[a-z0-9_-]+(/s[0-9]{2,3}(\.[1-9][0-9]*)?)?/?$. |
| `url` | string | No | A rottentomatoes.com movie, TV series or TV season URL; sub-pages such as /reviews or /cast-and-crew resolve to their title. Pattern: ^https?://(www\.)?rottentomatoes\.com/(m/tv)/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "audience_consensus": "Dune: Part Two is nearly three hours of exceptional sci-fi spectacle that needs to be seen on the biggest screen possible.",
  "audience_review_count": 10,
  "audience_reviews": [
    {
      "review": "Simplesmente impressionante, o filme nos transporta pra dentro da história, talvez porque é tecnicamente impecável, ou talvez porque eu sinto que tem coração...",
      "stars": 5
    }
  ],
  "critic_review_count": 10,
  "critic_reviews": [
    {
      "critic": "Jonathan Santos",
      "publication": "Primera Hora",
      "quote": "The suspense, intrigue, action, and special effects are on another level in this new installment of the sci-fi franchise. [Full Review in Spanish]"
    }
  ],
  "critics_consensus": "Visually thrilling and narratively epic, Dune: Part Two continues Denis Villeneuve's adaptation of the beloved sci-fi series in spectacular form.",
  "observed_at_ms": 1798478119696,
  "path": "m/dune_part_two",
  "type": "movie",
  "url": "https://www.rottentomatoes.com/m/dune_part_two"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `critics_consensus` | Official editorial summary describing overall critical reception for the title. |
| `audience_consensus` | Summary statement reflecting general audience sentiment and reactions. |
| `critic_review_count` | Number of recent critic reviews returned in the payload. |
| `critic_reviews[].critic` | Name of the critic who wrote the review. |
| `critic_reviews[].publication` | Media outlet or publication where the critic's review appeared. |
| `critic_reviews[].quote` | Excerpted quote from the critic's review. |
| `audience_review_count` | Number of recent audience reviews returned in the payload. |
| `audience_reviews[].stars` | User rating score out of 5 stars. |
| `audience_reviews[].review` | Full text of the audience member's written review. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the review summary was recorded. |

### Notes

- TV reviews are tracked per season rather than for an entire series; provide a season-specific path like `tv/<slug>/s01`.
- Returns up to the 40 most recent critic reviews and 40 most recent audience reviews; review publication dates, individual fresh/rotten flags, and pagination are not available.
- Titles that currently have no reviews return empty review arrays and a `no_reviews` warning.
- To look up Tomatometer percentages, audience scores, and aggregate counts rather than text quotes, use [rottentomatoes/title](title.md).
- Data comes from Rotten Tomatoes and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/rottentomatoes/reviews.json`](../../../catalog/models/rottentomatoes/reviews.json) · Store page: https://www.sandbase.ai/model/rottentomatoes/reviews
