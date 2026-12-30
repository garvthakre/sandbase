# Product Hunt Get Leaderboard API: pricing, parameters and code examples

`producthunt/get-leaderboard` · data API · Product Hunt · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/product-hunt.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=producthunt%2Fget-leaderboard#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull ranked Product Hunt launches, upvote totals, comment counts, and maker profiles filtered by date, time period, and topic slug.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=producthunt%2Fget-leaderboard#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=producthunt%2Fget-leaderboard#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "producthunt/get-leaderboard"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('producthunt/get-leaderboard', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("producthunt/get-leaderboard", {});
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
	result, err := c.Run(ctx, "producthunt/get-leaderboard", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/producthunt/get-leaderboard` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `date` | string |  | YYYY-MM-DD in Pacific time; defaults to today. Weekly uses the ISO week containing it, monthly its month. Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `limit` | number |  | Limit.  |
| `topic` | string |  | Topic slug like `artificial-intelligence` or a https://www.producthunt.com/topics/... URL.  |
| `cursor` | string |  | `next_cursor` from an earlier page.  |
| `period` | string |  | Period.  |

## Details

This API retrieves Product Hunt's ranked launch leaderboard for a specific day, week, or month in Pacific time. It accepts parameters such as target date, time period, topic slug, page size, and pagination cursor. The response provides an ordered list of featured launches including upvote totals, comment counts, rank positions, maker profiles, and linked product websites.

### Use cases

- Track daily top-ranking software products and their cumulative upvote counts.
- Identify trending products within a specific category like artificial intelligence over a given week.
- Archive historical monthly launch leaderboards for market and competitor research.
- Extract product landing pages and maker profile URLs from recently featured launches.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/producthunt/get-leaderboard" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from an earlier page. |
| `date` | string | No | YYYY-MM-DD in Pacific time; defaults to today. Weekly uses the ISO week containing it, monthly its month. Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `limit` | number | No | Limit. |
| `period` | string | No | Period. |
| `topic` | string | No | Topic slug like `artificial-intelligence` or a https://www.producthunt.com/topics/... URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "date": "2026-12-28",
  "launches": [
    {
      "comments": 82,
      "created_at": "2026-12-28T00:01:00-08:00",
      "daily_rank": 1,
      "featured_at": "2026-12-28T00:01:00-08:00",
      "id": "1259002",
      "makers": [
        {
          "name": "Artem Korchunov",
          "profile_url": "https://www.producthunt.com/@artemkorchunov",
          "username": "artemkorchunov"
        }
      ],
      "monthly_rank": null,
      "name": "AIWriteBook",
      "product": {
        "name": "AIWriteBook",
        "slug": "aiwritebook",
        "url": "https://www.producthunt.com/products/aiwritebook",
        "website_url": "https://aiwritebook.com"
      },
      "slug": "aiwritebook",
      "tagline": "Write, edit, format and distribute books in your voice",
      "thumbnail_url": "https://ph-files.imgix.net/launch-image-uploads/c963acc2-1f1a-43eb-b233-ea30dc1be676/da08bc9d5f13488442cc106dfdfe9005616e94d0fd875936f2a849fe8677f287.jpeg",
      "topics": [
        {
          "name": "Writing",
          "slug": "writing"
        }
      ],
      "url": "https://www.producthunt.com/posts/aiwritebook",
      "votes": 152,
      "weekly_rank": 1
    }
  ],
  "observed_at_ms": 1798474170126,
  "period": "daily",
  "topic": null,
  "total": 11
}
```

### Response fields

| Field | Meaning |
|---|---|
| `launches[].id` | The unique numeric identifier for the launch post as a string. |
| `launches[].daily_rank` | The integer position of the launch on the daily leaderboard. |
| `launches[].votes` | The total number of upvotes the launch post has accumulated. |
| `launches[].comments` | The total count of comments posted on the launch. |
| `launches[].featured_at` | The ISO 8601 timestamp with Pacific timezone offset indicating when the launch went live. |
| `launches[].makers[].username` | The Product Hunt account username of an individual credited as a maker. |
| `launches[].product.website_url` | The external website URL belonging to the featured product. |
| `launches[].topics[].slug` | The URL-friendly slug of a category topic assigned to the launch. |
| `total` | The total number of featured launches available on the leaderboard for the selected criteria. |

### Notes

- Dates must follow the YYYY-MM-DD format evaluated in Pacific time; weekly queries resolve to the containing ISO week, and monthly queries resolve to the entire calendar month.
- Results default to 20 launches per page and use cursor-based pagination via the next_cursor token.
- To discover tools by keyword rather than leaderboard rank, use the [producthunt/search-products](search-products.md) endpoint.
- Data comes from Product Hunt and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/producthunt/get-leaderboard.json`](../../../catalog/models/producthunt/get-leaderboard.json) · Store page: https://www.sandbase.ai/model/producthunt/get-leaderboard
