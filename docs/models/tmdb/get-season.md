# TMDB Season Episodes and Air Dates API: pricing, parameters and code examples

`tmdb/get-season` · data API · TMDB · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tmdb.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tmdb%2Fget-season#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Episode list and air dates of a season; is a new episode out yet.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tmdb%2Fget-season#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tmdb%2Fget-season#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tmdb/get-season", "season_number": 1, "tmdb_id": 258165}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tmdb/get-season', {'season_number': 1, 'tmdb_id': 258165})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tmdb/get-season", {
  "season_number": 1,
  "tmdb_id": 258165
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
	result, err := c.Run(ctx, "tmdb/get-season", sandbase.Params{
		"season_number": 1,
		"tmdb_id": 258165,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tmdb/get-season` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tmdb_id` | number | yes | TMDB TV show id.  |
| `season_number` | number | yes | Season number as TMDB numbers it (0 = specials).  |

## Details

This API retrieves metadata and a complete episode list for a specific season of a television series. It requires a show's TMDB ID and the target season number. The response provides season-level details alongside episode titles, air dates, runtimes, plot summaries, and user ratings.

### Use cases

- Building an episode guide with titles, runtimes, and plot synopses for a specific season.
- Checking scheduled episode air dates to see if a new episode has aired.
- Calculating total season watch duration by summing individual episode runtimes.
- Tracking viewer reception across a season using episode user score percentages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tmdb/get-season" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"season_number": 1, "tmdb_id": 258165}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `season_number` | number | Yes | Season number as TMDB numbers it (0 = specials). |
| `tmdb_id` | number | Yes | TMDB TV show id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "episode_count": 7,
  "episodes": [
    {
      "air_date": "2026-10-01",
      "episode_number": 1,
      "name": "Brothers",
      "overview": "Torn apart by a domineering father, brothers Adam and Charles Trask are forced into opposing paths to adulthood — one far away, one close to home.",
      "runtime_minutes": 51,
      "url": "https://www.themoviedb.org/tv/258165-east-of-eden/season/1/episode/1",
      "user_score_percent": 75
    }
  ],
  "name": "Limited Series",
  "observed_at_ms": 1797263136644,
  "season_number": 1,
  "tmdb_id": 258165,
  "url": "https://www.themoviedb.org/tv/258165-east-of-eden/season/1",
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `episode_count` | Total number of episodes included in the season. |
| `name` | Name or title of the season, such as 'Season 1' or 'Limited Series'. |
| `year` | Release year of the season. |
| `episodes[].episode_number` | Sequential number of the episode within the season. |
| `episodes[].name` | Title of the episode. |
| `episodes[].air_date` | Air date of the episode in YYYY-MM-DD format. |
| `episodes[].runtime_minutes` | Duration of the episode in minutes. |
| `episodes[].overview` | Plot summary or synopsis for the episode. |
| `episodes[].user_score_percent` | TMDB user rating score represented as a percentage out of 100. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the record was captured. |

### Notes

- Set `season_number` to `0` to look up show specials.
- All episodes for the requested season are returned in a single list without pagination.
- If you do not have the series ID, find it using [tmdb/search](search.md) or inspect overall show metadata with [tmdb/get-title](get-title.md).
- Data comes from TMDB and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tmdb/get-season.json`](../../../catalog/models/tmdb/get-season.json) · Store page: https://www.sandbase.ai/model/tmdb/get-season
