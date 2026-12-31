# PostgreSQL Community News API: pricing, parameters and code examples

`postgresql/list-news` · data API · PostgreSQL · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/postgresql.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=postgresql%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To retrieve recent PostgreSQL release announcements, ecosystem updates, and community news.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=postgresql%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=postgresql%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "postgresql/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('postgresql/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("postgresql/list-news", {});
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
	result, err := c.Run(ctx, "postgresql/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/postgresql/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of news items to return (default 20).  |
| `query` | string |  | Optional case-insensitive keyword filter applied to title and summary.  |

## Details

This API retrieves official PostgreSQL news items, community announcements, and ecosystem release notices. It accepts an optional keyword to filter announcements and an optional limit parameter to specify the maximum number of items returned.

### Use cases

- Tracking new releases and updates for PostgreSQL tools and extensions.
- Displaying recent PostgreSQL project news on an internal engineering dashboard.
- Searching recent announcements for specific topics such as major versions or committee updates.
- Sending automated notifications to developer channels when official community announcements are posted.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/postgresql/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of news items to return (default 20). |
| `query` | string | No | Optional case-insensitive keyword filter applied to title and summary. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "feed_url": "https://www.postgresql.org/news.rss",
  "items": [
    {
      "published_at": "Wed, 23 Dec 2026 00:00:00 +0000",
      "summary": "Pgpool Global Development Group is pleased to announce the availability of Pgpool-II 4.8.0. This is the first stable release of Pgpool-II 4.8.x. Pgpool-II is...",
      "title": "Pgpool-II 4.8.0 released.",
      "url": "https://www.postgresql.org/about/news/pgpool-ii-480-released-3503/"
    }
  ],
  "total_in_feed": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of news items returned in the response. |
| `feed_url` | The URL of the source RSS feed. |
| `items` | A list of news announcement items matching the request. |
| `items[].published_at` | The publication date and time formatted according to RFC 2822. |
| `items[].summary` | A short text summary or opening snippet of the announcement. |
| `items[].title` | The headline of the news item. |
| `items[].url` | The canonical URL to the full announcement on postgresql.org. |
| `total_in_feed` | The total count of items present in the upstream feed. |

### Notes

- The query parameter performs a case-insensitive search across both the title and summary fields.
- If limit is not specified, the API defaults to returning up to 20 news items.
- To track database releases directly instead of general news, use [postgresql/list-versions](list-versions.md), or check [postgresql/list-security-advisories](list-security-advisories.md) for vulnerability disclosures.
- Data comes from PostgreSQL and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/postgresql/list-news.json`](../../../catalog/models/postgresql/list-news.json) · Store page: https://www.sandbase.ai/model/postgresql/list-news
