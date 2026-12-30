# Wowhead Blue Tracker News API: pricing, parameters and code examples

`wowhead/blue-tracker-news` · data API · Wowhead · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/wowhead.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=wowhead%2Fblue-tracker-news#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a Blizzard news article mirrored by Wowhead Blue Tracker.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fblue-tracker-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=wowhead%2Fblue-tracker-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "wowhead/blue-tracker-news", "id": 24296142, "region": "eu"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('wowhead/blue-tracker-news', {'id': 24296142, 'region': 'eu'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("wowhead/blue-tracker-news", {
  "id": 24296142,
  "region": "eu"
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
	result, err := c.Run(ctx, "wowhead/blue-tracker-news", sandbase.Params{
		"id": 24296142,
		"region": "eu",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/wowhead/blue-tracker-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | Topic id as returned by `blue_tracker` (e.g. 2358236).  |
| `url` | string |  | A Wowhead Blue Tracker /blue-tracker/news/{region}/{slug}-{id} URL.  |
| `region` | string |  | Forum region: `us` or `eu`.  |

## Details

The Wowhead Blue Tracker News API retrieves the complete content and metadata of a Blizzard news article mirrored on Wowhead. It requires either a numeric article ID paired with a region code (`us` or `eu`), or a direct Wowhead Blue Tracker news article URL. The response includes the raw HTML body, original Blizzard source URL, observation timestamp, and article title.

### Use cases

- Ingesting full official Blizzard news and hotfix notes into an external database or archive.
- Displaying formatted Blizzard announcements within a gaming community portal or Discord integration.
- Cross-referencing mirrored Wowhead Blue Tracker entries with the official Blizzard publication URLs.
- Tracking official patch note revisions using the mirrored article's timestamp and HTML body.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/wowhead/blue-tracker-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 24296142, "region": "eu"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | Topic id as returned by `blue_tracker` (e.g. 2358236). |
| `region` | string | No | Forum region: `us` or `eu`. |
| `url` | string | No | A Wowhead Blue Tracker /blue-tracker/news/{region}/{slug}-{id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_html": "\n    <section class=\"blog\"><p>Here you'll find a list of hotfixes that address various issues related to World of Warcraft: Midnight, Mists of Pandaria Class...",
  "id": 24296142,
  "observed_at_ms": 1798442623417,
  "posted_relative": "2026/10/16",
  "region": "eu",
  "source_url": "https://worldofwarcraft.blizzard.com/en-gb/news/24296142",
  "title": "Hotfixes: October 6, 2026 — World of Warcraft — Blizzard News",
  "url": "https://www.wowhead.com/blue-tracker/news/eu/hotfixes-october-6-2026-world-of-warcraft-blizzard-news-24296142"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body_html` | The full content of the news article formatted as raw HTML. |
| `id` | The unique numeric identifier of the news topic. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the article content was fetched and recorded. |
| `posted_relative` | The publication date string as formatted by the source, formatted as YYYY/MM/DD. |
| `region` | The forum or Blizzard region identifier associated with the post, such as `eu` or `us`. |
| `source_url` | The direct URL pointing to the original article on Blizzard's official website. |
| `title` | The headline title of the mirrored news article. |
| `url` | The canonical URL of the mirrored news article on Wowhead Blue Tracker. |

### Notes

- Requests can be identified either by providing both `id` and `region`, or by providing a full `url` string matching the `/blue-tracker/news/{region}/{slug}-{id}` format.
- The `posted_relative` value retains the exact publication string from the source rather than being normalized into an absolute ISO timestamp.
- To obtain valid article IDs for use with this endpoint, query [wowhead/blue-tracker](blue-tracker.md) and filter for items where `kind` equals `news`.
- Data comes from Wowhead and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/wowhead/blue-tracker-news.json`](../../../catalog/models/wowhead/blue-tracker-news.json) · Store page: https://www.sandbase.ai/model/wowhead/blue-tracker-news
