# Steam Community Workshop and discussions Get Discussion API: pricing, parameters and code examples

`steamcommunity/get-discussion` · data API · Steam Community Workshop and discussions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/steam-community-workshop-and-discussions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=steamcommunity%2Fget-discussion#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pass a pasted topic link steamcommunity.com/app/<app_id>/discussions/<forum>/<topic_id>/ as url, or app_id, forum and topic_id from list_discussions.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=steamcommunity%2Fget-discussion#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=steamcommunity%2Fget-discussion#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "steamcommunity/get-discussion", "url": "https://steamcommunity.com/app/10/discussions/0/415058161127970260/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('steamcommunity/get-discussion', {'url': 'https://steamcommunity.com/app/10/discussions/0/415058161127970260/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("steamcommunity/get-discussion", {
  "url": "https://steamcommunity.com/app/10/discussions/0/415058161127970260/"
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
	result, err := c.Run(ctx, "steamcommunity/get-discussion", sandbase.Params{
		"url": "https://steamcommunity.com/app/10/discussions/0/415058161127970260/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/steamcommunity/get-discussion` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Topic page, e.g. https://steamcommunity.com/app/294100/discussions/0/834999789639730872/ (a ?ctp=<page> in it selects the page). Use this or app_id with topic_id.  |
| `page` | number |  | 1-based page of 15 replies. Default 1.  |
| `forum` | number |  | Subforum number from the topic URL /app/<app_id>/discussions/<forum>/<topic_id>/. Default 0 (General Discussions). Use with app_id and topic_id.  |
| `app_id` | number |  | Steam app id of the game, e.g. 294100. Use with topic_id instead of url.  |
| `topic_id` | string |  | Numeric discussion topic id, the last path segment of /app/<app_id>/discussions/<forum>/<topic_id>/, e.g. "834999789639730872". Pattern: ^[1-9][0-9]{0,19}$.  |

## Details

This API retrieves a single Steam game discussion thread, returning its title, original post text, metadata, total reply count, and a page of up to 15 replies. It accepts either a direct Steam discussion URL or a combination of `app_id`, `topic_id`, and an optional `forum` identifier. Results do not include user identities, avatars, or profile links.

### Use cases

- Extract player sentiment and feedback regarding specific bugs or game updates from a targeted discussion thread.
- Monitor active community discussions discovered through [steamcommunity/list-discussions](list-discussions.md).
- Archive game support threads and user-contributed troubleshooting steps.
- Ingest forum reply text into language models or analytics pipelines for community trend analysis.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/steamcommunity/get-discussion" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://steamcommunity.com/app/10/discussions/0/415058161127970260/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `app_id` | number | No | Steam app id of the game, e.g. 294100. Use with topic_id instead of url. |
| `forum` | number | No | Subforum number from the topic URL /app/<app_id>/discussions/<forum>/<topic_id>/. Default 0 (General Discussions). Use with app_id and topic_id. |
| `page` | number | No | 1-based page of 15 replies. Default 1. |
| `topic_id` | string | No | Numeric discussion topic id, the last path segment of /app/<app_id>/discussions/<forum>/<topic_id>/, e.g. "834999789639730872". Pattern: ^[1-9][0-9]{0,19}$. |
| `url` | string | No | Topic page, e.g. https://steamcommunity.com/app/294100/discussions/0/834999789639730872/ (a ?ctp=<page> in it selects the page). Use this or app_id with topic_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "next_page": null,
  "observed_at_ms": 1798478112749,
  "page": 1,
  "page_size": 15,
  "replies": [
    {
      "comment_id": "415058161127984931",
      "number": 1,
      "posted_at": "2026-12-25T12:32:14Z",
      "posted_time": 1798201934,
      "text": "no"
    }
  ],
  "topic": {
    "app_id": 10,
    "forum": 0,
    "forum_name": "General Discussions",
    "posted_at": "2026-12-25T10:23:22Z",
    "posted_time": 1798194202,
    "reply_count": 12,
    "text": "don't bother, dead servers, botted servers, admins on servers are below 70IQ",
    "title": "dead game",
    "topic_id": "415058161127970260",
    "url": "https://steamcommunity.com/app/10/discussions/0/415058161127970260/"
  },
  "total_pages": 1
}
```

### Response fields

| Field | Meaning |
|---|---|
| `topic.title` | The headline or title of the discussion thread. |
| `topic.text` | The plain text content of the thread's opening post. |
| `topic.posted_at` | UTC timestamp when the opening post was published, formatted as an ISO 8601 string. |
| `topic.reply_count` | Total number of replies posted to the topic across all pages. |
| `page` | The 1-based page number of replies returned in the current response. |
| `next_page` | The next 1-based page number to request, or null if there are no subsequent pages. |
| `replies[].number` | The sequential 1-based index of the reply within the entire discussion thread. |
| `replies[].text` | The plain text message body of the reply. |
| `replies[].posted_time` | Unix epoch timestamp in seconds indicating when the reply was posted. |

### Notes

- Supply either `url` or both `app_id` and `topic_id` (with `forum` defaulting to 0 for General Discussions).
- Replies are sorted in chronological order (oldest first) in fixed batches of up to 15 per page; use `page` and `next_page` to paginate.
- The `topic` object containing the opening post repeats identically across every paginated reply request.
- Group forums and Steam-wide community discussions are not supported; use [steamcommunity/list-discussions](list-discussions.md) to discover valid game-specific topic IDs.
- Data comes from Steam Community Workshop and discussions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/steamcommunity/get-discussion.json`](../../../catalog/models/steamcommunity/get-discussion.json) · Store page: https://www.sandbase.ai/model/steamcommunity/get-discussion
