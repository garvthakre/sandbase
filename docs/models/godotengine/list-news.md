# Godot Engine List News API: pricing, parameters and code examples

`godotengine/list-news` · data API · Godot Engine · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/godot-engine.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=godotengine%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To read the latest Godot Engine official news and announcements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=godotengine%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=godotengine%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "godotengine/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('godotengine/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("godotengine/list-news", {});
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
	result, err := c.Run(ctx, "godotengine/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/godotengine/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Optional case-insensitive keyword filter.  |

## Details

The Godot Engine List News API returns recent official news articles, developer blog posts, and release announcements. It accepts an optional numeric limit and an optional keyword query to filter items. When no parameters are provided, it returns the most recent updates.

### Use cases

- Displaying recent official Godot news inside a custom launcher or dashboard.
- Posting automated chat alerts when new dev snapshot or release articles appear.
- Searching past engine announcements for specific feature keywords or milestones.
- Aggregating official game engine updates for a multi-platform developer feed.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/godotengine/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `query` | string | No | Optional case-insensitive keyword filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 15,
  "items": [
    {
      "published_at": "Wed, 23 Dec 2026 12:00:00 +0000",
      "summary": "One last gift before the holidays!",
      "title": "Dev snapshot: Godot 4.9 dev 1",
      "url": "https://godotengine.org/article/dev-snapshot-godot-4-9-dev-1/"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of news items returned in the current response. |
| `items[]` | A list of news articles and announcements matching the request parameters. |
| `items[].published_at` | The publication date and time formatted as an RFC 2822 timestamp. |
| `items[].summary` | A plain-text excerpt summarizing the contents of the news post. |
| `items[].title` | The headline of the news post or announcement. |
| `items[].url` | The absolute URL pointing to the full article on the Godot Engine website. |

### Notes

- The query parameter performs a case-insensitive keyword search against available news items.
- If no articles match the specified search term, items returns an empty list and count is 0.
- To retrieve engine binary releases and version tags instead of blog articles, use [godotengine/list-releases](list-releases.md).
- Data comes from Godot Engine and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/godotengine/list-news.json`](../../../catalog/models/godotengine/list-news.json) · Store page: https://www.sandbase.ai/model/godotengine/list-news
