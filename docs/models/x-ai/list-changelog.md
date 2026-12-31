# xAI Product Changelog API: pricing, parameters and code examples

`x-ai/list-changelog` · data API · xAI · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/xai.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=x-ai%2Flist-changelog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To see what shipped in a Grok Bot or Grok Build release, when a feature landed, or what changed recently.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Flist-changelog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=x-ai%2Flist-changelog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "x-ai/list-changelog", "product": "bot"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('x-ai/list-changelog', {'product': 'bot'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("x-ai/list-changelog", {
  "product": "bot"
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
	result, err := c.Run(ctx, "x-ai/list-changelog", sandbase.Params{
		"product": "bot",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/x-ai/list-changelog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Case-insensitive text to match.  |
| `url` | string |  | A grok.com/product/{bot,build}/changelog URL or a legacy x.ai changelog URL; x.ai/changelog itself means Grok Build.  |
| `limit` | number |  | Releases per page (default 10).  |
| `since` | string |  | Only releases on or after this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `offset` | number |  | Matched releases to skip.  |
| `product` | string |  | `bot` (Grok Bot) or `build` (Grok Build).  |

## Details

Returns release changelog entries for Grok Bot or Grok Build in reverse chronological order. You specify the target product using either the `product` parameter (`bot` or `build`) or by passing a direct changelog `url`. The endpoint supports text filtering, date cutoffs, and standard offset-based pagination.

### Use cases

- Audit new features, improvements, and fixes shipped in recent Grok Bot releases.
- Search the Grok Build changelog for specific keywords to identify when a tool or capability was added.
- Filter updates released on or after a specified date to generate automated internal digest reports.
- Track version numbers and direct links to release notes entries for technical documentation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/x-ai/list-changelog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"product": "bot"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Releases per page (default 10). |
| `offset` | number | No | Matched releases to skip. |
| `product` | string | No | `bot` (Grok Bot) or `build` (Grok Build). |
| `q` | string | No | Case-insensitive text to match. |
| `since` | string | No | Only releases on or after this date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `url` | string | No | A grok.com/product/{bot,build}/changelog URL or a legacy x.ai changelog URL; x.ai/changelog itself means Grok Build. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "entries": [
    {
      "changes": [
        {
          "category": "New",
          "text": "Tag @Bot in any Slack thread and your own Bot replies there with its own name and picture. Requires Grok Bot Desktop 1.14.0 or later."
        }
      ],
      "date": "2026-12-20",
      "summary": null,
      "title": "Point and Chat, app connecting, and bot computer",
      "url": "https://grok.com/product/bot/changelog#2026-12-20",
      "version": null
    }
  ],
  "latest_version": null,
  "matched_entries": 69,
  "next_offset": 10,
  "observed_at_ms": 1798477923921,
  "product": "bot",
  "query": {
    "limit": 10,
    "offset": 0,
    "q": null,
    "since": null
  },
  "rss_url": "https://grok.com/product/bot/changelog/rss.xml",
  "title": "Grok Bot Changelog",
  "total_entries": 69,
  "url": "https://grok.com/product/bot/changelog"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of changelog entries returned in the current page. |
| `matched_entries` | The total number of entries matching the specified filter criteria across all pages. |
| `next_offset` | The offset value to supply in subsequent requests to retrieve the next page of results, or null if no more entries remain. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the changelog data was recorded. |
| `entries[].date` | The release date of the changelog entry in YYYY-MM-DD format. |
| `entries[].title` | The headline summarizing the release entry. |
| `entries[].changes[].category` | The classification tag for the specific update, such as 'New'. |
| `entries[].changes[].text` | A detailed description of the individual feature, fix, or update. |
| `entries[].url` | The direct URL with an anchor fragment pointing to the release entry on the web. |
| `rss_url` | The URL of the source RSS feed used for the product's changelog. |

### Notes

- Date filters supplied in `since` must match the `YYYY-MM-DD` pattern.
- Pagination is controlled using `limit` (defaulting to 10) and `offset`, with `next_offset` indicating the next cursor.
- Search text in `q` performs case-insensitive matching across entry titles, summaries, and individual change descriptions.
- For general news announcements or model updates, use [x-ai/list-news](list-news.md) or [x-ai/release-notes](release-notes.md).
- Data comes from xAI and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/x-ai/list-changelog.json`](../../../catalog/models/x-ai/list-changelog.json) · Store page: https://www.sandbase.ai/model/x-ai/list-changelog
