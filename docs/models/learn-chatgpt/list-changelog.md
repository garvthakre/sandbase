# ChatGPT and Codex docs List Changelog API: pricing, parameters and code examples

`learn-chatgpt/list-changelog` · data API · ChatGPT and Codex docs · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/chatgpt-and-codex-docs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=learn-chatgpt%2Flist-changelog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To answer what changed in ChatGPT or Codex and when (model retirements, new features, app releases), with dates and source URLs.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=learn-chatgpt%2Flist-changelog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=learn-chatgpt%2Flist-changelog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "learn-chatgpt/list-changelog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('learn-chatgpt/list-changelog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("learn-chatgpt/list-changelog", {});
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
	result, err := c.Run(ctx, "learn-chatgpt/list-changelog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/learn-chatgpt/list-changelog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Words that must all appear in title, summary or content (case-insensitive).  |
| `limit` | number |  | Limit.  |
| `since` | string |  | Earliest entry date, inclusive (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `until` | string |  | Latest entry date, inclusive (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$.  |
| `offset` | number |  | Offset.  |
| `max_chars` | number |  | Truncate each entry content to this many characters.  |

## Details

This API returns release notes and changelog entries for ChatGPT and Codex, covering updates to applications, CLI versions, models, and administrative tools. Requests accept optional parameters to search by keyword, filter by date ranges, paginate via offsets, or truncate entry text.

### Use cases

- Tracking when specific model retirements or default model changes took effect.
- Auditing newly released Codex CLI commands and configuration flags over a specific date range.
- Displaying recent ChatGPT app feature announcements inside an internal developer dashboard.
- Searching past release notes for specific keywords or error fixes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/learn-chatgpt/list-changelog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Limit. |
| `max_chars` | number | No | Truncate each entry content to this many characters. |
| `offset` | number | No | Offset. |
| `q` | string | No | Words that must all appear in title, summary or content (case-insensitive). |
| `since` | string | No | Earliest entry date, inclusive (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$. |
| `until` | string | No | Latest entry date, inclusive (YYYY-MM-DD). Pattern: ^\d{4}-\d{2}-\d{2}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "entries": [
    {
      "content": "<h2>New Features</h2>\n<ul>\n<li>Set reasoning effort with <code>--effort</code> in <code>codex exec</code> and <code>codex review</code>. Local runs also supp...",
      "content_chars": 121381,
      "date": "2026-12-23",
      "id": "github-release-493867928",
      "source_url": "https://developers.openai.com/codex/changelog/#github-release-493867928",
      "summary": "0.180.0",
      "title": "Codex CLI Release: 0.180.0",
      "truncated": false,
      "url": "https://learn.chatgpt.com/docs/changelog#github-release-493867928"
    }
  ],
  "feed_title": "ChatGPT & Codex changelog",
  "matched": 200,
  "newest_date": "2026-12-23",
  "next_offset": 10,
  "observed_at_ms": 1798475168826,
  "query": {
    "limit": 10,
    "max_chars": null,
    "offset": 0,
    "q": null,
    "since": null,
    "until": null
  },
  "source_url": "https://learn.chatgpt.com/docs/changelog/rss.xml",
  "total_entries": 200
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Number of changelog entries returned in the current response page. |
| `entries[].id` | Unique string identifier for the changelog entry. |
| `entries[].date` | Publication date of the release note in YYYY-MM-DD format. |
| `entries[].title` | Headline or release name of the changelog entry. |
| `entries[].summary` | Brief summary or version tag for the update. |
| `entries[].content` | Full text of the changelog entry, formatted as HTML. |
| `entries[].truncated` | Boolean indicating whether the content field was cut short by the max_chars parameter. |
| `entries[].source_url` | Canonical web URL linking directly to the specific release anchor. |
| `matched` | Total number of changelog entries that satisfy the applied query filters. |
| `next_offset` | Offset integer to pass in subsequent requests for fetching the next page of entries, or null if no further entries exist. |

### Notes

- Date filters ('since' and 'until') require dates formatted as YYYY-MM-DD.
- Pagination uses 'offset' and 'limit', with 'next_offset' indicating the next record index to retrieve.
- The 'q' parameter searches case-insensitively across entry titles, summaries, and body content.
- To search general documentation guides instead of release notes, use [learn-chatgpt/search-docs](search-docs.md).
- Data comes from ChatGPT and Codex docs and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/learn-chatgpt/list-changelog.json`](../../../catalog/models/learn-chatgpt/list-changelog.json) · Store page: https://www.sandbase.ai/model/learn-chatgpt/list-changelog
