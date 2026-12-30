# Yahoo Fantasy Basketball Player News API: pricing, parameters and code examples

`basketball-fantasysports-yahoo/player-news` · data API · Yahoo Fantasy Basketball · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/yahoo-fantasy-basketball.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=basketball-fantasysports-yahoo%2Fplayer-news#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Recent news about a player resolved by search_players (news_url / player_id).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=basketball-fantasysports-yahoo%2Fplayer-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=basketball-fantasysports-yahoo%2Fplayer-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "basketball-fantasysports-yahoo/player-news", "player_id": "3704"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('basketball-fantasysports-yahoo/player-news', {'player_id': '3704'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("basketball-fantasysports-yahoo/player-news", {
  "player_id": "3704"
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
	result, err := c.Run(ctx, "basketball-fantasysports-yahoo/player-news", sandbase.Params{
		"player_id": "3704",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/basketball-fantasysports-yahoo/player-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `player_id` | string |  | Yahoo player id (e.g. 3704). Pattern: ^[0-9]{1,9}$.  |
| `player_url` | string |  | Pattern: ^https?://(www\.)?sports\.yahoo\.com/nba/players/[0-9]{1,9}(/.*)?$.  |

## Details

This API retrieves public Yahoo Sports news articles associated with a specific NBA player. It returns a list of indexed stories with titles, summaries, publication timestamps, authors, and publisher URLs. Requests require either a numeric Yahoo player ID or the player's full Yahoo Sports profile URL.

### Use cases

- Displaying recent news headlines on a player's profile page.
- Monitoring external media coverage and game recaps involving a specific NBA athlete.
- Linking users to original publisher articles and Yahoo Sports syndications for player updates.
- Aggregating player-specific editorial content alongside fantasy team rosters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/basketball-fantasysports-yahoo/player-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"player_id": "3704"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `player_id` | string | No | Yahoo player id (e.g. 3704). Pattern: ^[0-9]{1,9}$. |
| `player_url` | string | No | Pattern: ^https?://(www\.)?sports\.yahoo\.com/nba/players/[0-9]{1,9}(/.*)?$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "authors": [
        "Dallin Ballard"
      ],
      "canonical_url": "https://gamedaypenn.com/maxey-explodes-for-39-as-sixers-edge-clippers-without-lebron/",
      "clickthrough_url": "https://sports.yahoo.com/nba/articles/maxey-explodes-39-sixers-edge-170146913.html",
      "content_type": "Story",
      "display_time": "2026-12-28T17:01:46Z",
      "id": "37a5fc7c-1723-3932-b19b-f7abca860a79",
      "provider": "Gameday Penn",
      "publish_time": "2026-12-28T17:01:46Z",
      "source_host": "gamedaypenn.com",
      "summary": "Tyrese Maxey scores a career-high 39 points to lead the 76ers past the Clippers. See the game stats and what it means for Philly.",
      "title": "Maxey Explodes For 39 As Sixers Edge Clippers Without LeBron"
    }
  ],
  "observed_at_ms": 1798478297368,
  "player_id": "3704",
  "player_name": "LeBron James",
  "source_url": "https://sports.yahoo.com/nba/players/3704/news/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of news article objects returned in the current response. |
| `player_id` | The Yahoo Sports numeric identifier for the requested player. |
| `player_name` | The full name of the requested player. |
| `items[].id` | Unique UUID assigned to the news story. |
| `items[].title` | Headline of the news article. |
| `items[].summary` | Short text excerpt or summary of the article contents. |
| `items[].provider` | Name of the publisher or syndication source that produced the content. |
| `items[].canonical_url` | Original direct URL to the story on the source publisher's domain. |
| `items[].publish_time` | Timestamp when the article was published, formatted as an ISO 8601 UTC string. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the news feed was captured. |

### Notes

- Identify players by supplying a 1 to 9 digit string in `player_id` or by passing a complete Yahoo Sports URL in `player_url`.
- You can find player IDs using [basketball-fantasysports-yahoo/search-players](search-players.md) or browse lists via [basketball-fantasysports-yahoo/list-players](list-players.md).
- This endpoint accesses public Yahoo Sports news articles and does not pull notes from private, login-gated Yahoo Fantasy league player panels.
- Data comes from Yahoo Fantasy Basketball and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/basketball-fantasysports-yahoo/player-news.json`](../../../catalog/models/basketball-fantasysports-yahoo/player-news.json) · Store page: https://www.sandbase.ai/model/basketball-fantasysports-yahoo/player-news
