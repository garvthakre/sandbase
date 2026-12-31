# Slack Developer Documentation Platform Changelog API: pricing, parameters and code examples

`slack/list-changelog` · data API · Slack Developer Documentation · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/slack-developer-documentation.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=slack%2Flist-changelog#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To check recent Slack API changes, deprecations, and developer platform announcements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=slack%2Flist-changelog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=slack%2Flist-changelog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "slack/list-changelog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('slack/list-changelog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("slack/list-changelog", {});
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
	result, err := c.Run(ctx, "slack/list-changelog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/slack/list-changelog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Optional case-insensitive keyword filter.  |

## Details

This API retrieves recent changelog entries from the official Slack developer documentation. It returns entry titles, publication timestamps, summaries, and links to full articles, with optional parameters to limit item count and filter by keyword.

### Use cases

- Track Slack API deprecations and breaking changes to plan application updates.
- Monitor release notes for Slack developer tools like the Slack CLI and SDKs.
- Notify engineering teams automatically when new Slack platform capabilities are announced.
- Search the developer changelog for specific keywords to check recent changes to an API feature.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/slack/list-changelog" \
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
  "count": 20,
  "items": [
    {
      "published_at": "Mon, 21 Dec 2026 00:00:00 GMT",
      "summary": "You can now describe what you're trying to build in the search bar and get the most useful pages back. For example, the query \"let users pick a date in a for...",
      "title": "Search docs.slack.dev in plain language",
      "url": "https://docs.slack.dev/changelog/2026/12/21/semantic-search"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of changelog entries returned in the response. |
| `items` | An array of changelog entries matching the query parameters. |
| `items[].published_at` | The date and time the entry was published, formatted as an RFC 2822 GMT string. |
| `items[].summary` | A brief text preview or excerpt describing the changelog entry. |
| `items[].title` | The headline or title of the changelog announcement. |
| `items[].url` | The direct web URL to the full changelog post on docs.slack.dev. |

### Notes

- The query parameter accepts a case-insensitive string to filter posts by keyword.
- The limit parameter controls the maximum number of changelog items returned in items.
- To search guides and API reference articles instead of changelog entries, use [slack/search-docs](search-docs.md).
- Data comes from Slack Developer Documentation and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/slack/list-changelog.json`](../../../catalog/models/slack/list-changelog.json) · Store page: https://www.sandbase.ai/model/slack/list-changelog
