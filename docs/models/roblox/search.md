# Roblox Experience Search API: pricing, parameters and code examples

`roblox/search` · data API · Roblox · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/roblox.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=roblox%2Fsearch#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Find Roblox games about a topic or by name (tower defense, obby, Adopt Me) and see how many are playing each.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=roblox%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=roblox%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "roblox/search", "query": "adopt me"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('roblox/search', {'query': 'adopt me'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("roblox/search", {
  "query": "adopt me"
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
	result, err := c.Run(ctx, "roblox/search", sandbase.Params{
		"query": "adopt me",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/roblox/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Keywords, such as tower defense.  |
| `page_token` | string |  | next_page_token from the previous page.  |

## Details

This API searches Roblox experiences by keyword using Roblox's internal search algorithm. It returns universe and place IDs, experience titles, current player counts, like ratios, and content maturity ratings. Requests require a keyword search string and can accept a page token for pagination.

### Use cases

- Find place and universe identifiers for specific Roblox games by name.
- Compare active concurrent player counts across games within a genre such as tower defense or roleplay.
- Monitor search visibility and ranking positions for designated target keywords.
- Evaluate user sentiment across competing experiences using upvotes, downvotes, and like ratios.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/roblox/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "adopt me"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page_token` | string | No | next_page_token from the previous page. |
| `query` | string | Yes | Keywords, such as tower defense. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "has_more": true,
  "next_page_token": "eyJzdGFydCI6NDAsImNvdW50Ijo0MCwiZW5kT2ZQYWdlIjpmYWxzZX0=",
  "observed_at_ms": 1798333086758,
  "query": "adopt me",
  "records": [
    {
      "content_maturity": "minimal",
      "down_votes": 1519989,
      "genre": null,
      "is_sponsored": false,
      "like_ratio": 86.5,
      "name": "[🎄] Adopt Me!",
      "playing": 368897,
      "position": 1,
      "root_place_id": 920587237,
      "universe_id": 383310974,
      "up_votes": 9724163,
      "url": "https://www.roblox.com/games/920587237"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].name` | The title of the Roblox experience. |
| `records[].universe_id` | The unique numerical identifier for the experience universe. |
| `records[].root_place_id` | The numerical ID of the starting place used to launch the experience. |
| `records[].playing` | The number of active players currently in the experience. |
| `records[].like_ratio` | The percentage of positive ratings relative to total votes, formatted as a float between 0 and 100. |
| `records[].content_maturity` | The content maturity classification assigned to the game, such as minimal. |
| `records[].position` | The 1-based index representing the experience's position in the search results. |
| `next_page_token` | An opaque string to provide in the page_token parameter to retrieve the next 40 results. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the search result data was retrieved. |

### Notes

- Results return 40 experiences per page; pass next_page_token as page_token to fetch subsequent pages.
- Roblox's ranking algorithm automatically pads weak or low-volume search queries with popular experiences, so searches do not return empty lists.
- Use the returned universe_id with [Roblox Experience](experience.md) to retrieve detailed game settings, descriptions, and developer information.
- To view top-ranked experiences across the platform without submitting search terms, use [Roblox Charts](charts.md).
- Data comes from Roblox and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/roblox/search.json`](../../../catalog/models/roblox/search.json) · Store page: https://www.sandbase.ai/model/roblox/search
