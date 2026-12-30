# Yahoo Fantasy Football Player News API: pricing, parameters and code examples

`football-fantasysports-yahoo/player-news` · data API · Yahoo Fantasy Football · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-fantasy-football.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=football-fantasysports-yahoo%2Fplayer-news#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent news about a player resolved by search_players (news_url / player_id).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=football-fantasysports-yahoo%2Fplayer-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=football-fantasysports-yahoo%2Fplayer-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "football-fantasysports-yahoo/player-news", "player_id": "30977"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('football-fantasysports-yahoo/player-news', {'player_id': '30977'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("football-fantasysports-yahoo/player-news", {
  "player_id": "30977"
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
	result, err := c.Run(ctx, "football-fantasysports-yahoo/player-news", sandbase.Params{
		"player_id": "30977",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/football-fantasysports-yahoo/player-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `player_id` | string |  | Yahoo player id (e.g. 30977). Pattern: ^[0-9]{1,9}$.  |
| `player_url` | string |  | Pattern: ^https?://(www\.)?sports\.yahoo\.com/nfl/players/[0-9]{1,9}(/.*)?$.  |

## Details

This API retrieves the public Yahoo Sports news feed for an individual NFL player. It returns a list of recent news articles, including titles, summaries, publisher details, timestamps, and article URLs. Requests require either a numeric Yahoo player ID or the player's full Yahoo Sports profile URL.

### Use cases

- Displaying recent injury updates and beat-writer news feeds on custom fantasy roster views.
- Scanning player headlines for real-time status changes prior to setting weekly fantasy football lineups.
- Aggregating syndicated articles and canonical source links across multiple sports news publishers.
- Linking external media coverage directly to player profile pages within sports apps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/football-fantasysports-yahoo/player-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player_id": "30977"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player_id` | string | No | Yahoo player id (e.g. 30977). Pattern: ^[0-9]{1,9}$. |
| `player_url` | string | No | Pattern: ^https?://(www\.)?sports\.yahoo\.com/nfl/players/[0-9]{1,9}(/.*)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "authors": [
        "Mac Pham"
      ],
      "canonical_url": "https://theleadsm.com/have-the-buffalo-bills-solved-their-biggest-weaknesses/",
      "clickthrough_url": "https://sports.yahoo.com/nfl/articles/buffalo-bills-solved-biggest-weaknesses-171008953.html",
      "content_type": "Story",
      "display_time": "2026-12-28T17:10:08Z",
      "id": "78e6a637-4805-378e-a474-bc9f2cf730d9",
      "provider": "The Lead",
      "publish_time": "2026-12-28T17:10:08Z",
      "source_host": "theleadsm.com",
      "summary": "While the Buffalo Bills have been in the conversation for best team in the league, there are a couple of critical holes they must solve. Offensively, they st...",
      "title": "Have the Buffalo Bills Solved Their Biggest Weaknesses?"
    }
  ],
  "observed_at_ms": 1798478499498,
  "player_id": "30977",
  "player_name": "Josh Allen",
  "source_url": "https://sports.yahoo.com/nfl/players/30977/news/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of news article items returned in the response array. |
| `items[].title` | The headline of the published news article. |
| `items[].summary` | A short excerpt or snippet summarizing the contents of the article. |
| `items[].provider` | The publishing outlet or content network credited for the story. |
| `items[].canonical_url` | The primary original web address for the article hosted on the publisher's domain. |
| `items[].clickthrough_url` | The Yahoo Sports URL used to access or redirect to the story. |
| `items[].publish_time` | The date and time the article was published, represented as an ISO 8601 UTC timestamp. |
| `player_id` | The numeric Yahoo player identifier associated with the news feed. |
| `player_name` | The full display name of the NFL player. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the data was scraped or captured. |

### Notes

- You can look up valid player IDs or profile URLs using [football-fantasysports-yahoo/search-players](search-players.md).
- Requests accept either a numeric `player_id` (up to 9 digits) or a fully qualified Yahoo Sports `player_url` matching the standard NFL player path.
- This endpoint accesses the public Yahoo Sports article index and does not include private or login-gated Yahoo Fantasy player note popups.
- Data comes from Yahoo Fantasy Football and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/football-fantasysports-yahoo/player-news.json`](../../../catalog/models/football-fantasysports-yahoo/player-news.json) · Store page: https://www.sandbase.ai/model/football-fantasysports-yahoo/player-news
