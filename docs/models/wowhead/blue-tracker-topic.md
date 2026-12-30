# Wowhead Blue Tracker Topic API: pricing, parameters and code examples

`wowhead/blue-tracker-topic` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fblue-tracker-topic#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read the full Blizzard replies of a topic listed by `blue_tracker` (kind `topic`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fblue-tracker-topic#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fblue-tracker-topic#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/blue-tracker-topic", "id": 2358236, "region": "us"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/blue-tracker-topic', {'id': 2358236, 'region': 'us'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/blue-tracker-topic", {
  "id": 2358236,
  "region": "us"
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
	result, err := c.Run(ctx, "wowhead/blue-tracker-topic", sandbase.Params{
		"id": 2358236,
		"region": "us",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/blue-tracker-topic` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | Topic id as returned by `blue_tracker` (e.g. 2358236).  |
| `url` | string |  | Alternatively, a wowhead.com Blue Tracker topic URL (`/blue-tracker/topic/{region}/{slug}-{id}`).  |
| `region` | string |  | Forum region: `us` or `eu`.  |

## Details

This API retrieves the official Blizzard developer and staff posts from a single forum topic mirrored on Wowhead's Blue Tracker. It returns topic details, forum metadata, and an array of individual posts containing author information, timestamps, and HTML content. Requests require either a topic ID combined with a forum region, or a direct Wowhead Blue Tracker topic URL.

### Use cases

- Fetch the complete text of an official Blizzard announcement found via the Blue Tracker list.
- Archive official developer explanations and patch note follow-ups posted across a forum thread.
- Display formatted developer replies inside community dashboards or chat bots.
- Track post counts and staff participation across specific Blizzard forum categories.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/blue-tracker-topic" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 2358236, "region": "us"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | Topic id as returned by `blue_tracker` (e.g. 2358236). |
| `region` | string | No | Forum region: `us` or `eu`. |
| `url` | string | No | Alternatively, a wowhead.com Blue Tracker topic URL (`/blue-tracker/topic/{region}/{slug}-{id}`). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 1,
  "forum": "World of Warcraft: Forever General Discussion",
  "id": 2358236,
  "observed_at_ms": 1798442675633,
  "posts": [
    {
      "author": "Blizzard Entertainment",
      "blue": true,
      "body_html": "<p><a href=\"https://bnetcmsus-a.akamaihd.net/cms/blog_header/to/TO55V6TRR1RW1790054798721.png\"><img src=\"https://bnetcmsus-a.akamaihd.net/cms/blog_header/to/...",
      "id": 30155347,
      "index": 1,
      "job_title": "Blizzard News",
      "lang": "en",
      "posted_at": "2026-09-22T14:00:31-05:00",
      "posted_local": "2026-09-22 14:00:31"
    }
  ],
  "region": "us",
  "title": "WoW: Forever Meet the New Skyborne",
  "url": "https://www.wowhead.com/blue-tracker/topic/us/wow-forever-meet-the-new-skyborne-2358236"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique numeric identifier for the forum topic. |
| `title` | Title of the forum topic. |
| `forum` | Name of the Blizzard forum section where the topic was published. |
| `count` | Number of tracked Blizzard posts returned in the topic. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds indicating when the topic was recorded. |
| `posts[].id` | Unique numeric identifier for the individual forum post. |
| `posts[].author` | Name of the Blizzard staff member or official account that authored the post. |
| `posts[].job_title` | Official job title or role displayed for the author, such as Community Manager or Blizzard News. |
| `posts[].posted_at` | Publication timestamp in ISO 8601 format with timezone offset. |
| `posts[].body_html` | Raw HTML markup representing the content of the forum post. |

### Notes

- You can target a thread by providing both `id` and `region` (`us` or `eu`), or by passing a full Wowhead topic `url`.
- The `posts` array includes only official Blizzard posts flagged with `blue: true`; general player replies are not included.
- Topic IDs and regions can be gathered by first querying [wowhead/blue-tracker](blue-tracker.md) for items of kind `topic`.
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/blue-tracker-topic.json`](../../../catalog/models/wowhead/blue-tracker-topic.json) · Store page: https://www.sandbase.ai/model/wowhead/blue-tracker-topic
