# Federal Trade Commission List Blog Posts API: pricing, parameters and code examples

`ftc/list-blog-posts` · data API · Federal Trade Commission · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/federal-trade-commission.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ftc%2Flist-blog-posts#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading official FTC business guidance, competition analysis, and consumer fraud data spotlights.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ftc%2Flist-blog-posts#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ftc%2Flist-blog-posts#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ftc/list-blog-posts"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ftc/list-blog-posts', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ftc/list-blog-posts", {});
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
	result, err := c.Run(ctx, "ftc/list-blog-posts", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ftc/list-blog-posts` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `blog` | string |  | FTC blog feed (default business).  |
| `limit` | number |  | Maximum posts per page (default 20, max 100).  |
| `query` | string |  | Optional substring filter on title or summary.  |
| `offset` | number |  | Zero-based result offset (default 0).  |
| `continuation` | string |  | Opaque pagination token from a previous response.  |

## Details

This API retrieves blog posts published by the Federal Trade Commission, covering business guidance, competition analysis, and consumer protection spotlights. Requests can specify a target blog feed and filter by keyword queries. Pagination is handled through offset or continuation tokens.

### Use cases

- Tracking new regulatory compliance updates and business guidance published by the FTC.
- Monitoring antitrust discussions and enforcement perspectives in Competition Matters posts.
- Extracting fraud reports and consumer loss statistics from Data Spotlight articles.
- Searching historic guidance by topic or industry keyword using substring search.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ftc/list-blog-posts" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `blog` | string | No | FTC blog feed (default business). |
| `continuation` | string | No | Opaque pagination token from a previous response. |
| `limit` | number | No | Maximum posts per page (default 20, max 100). |
| `offset` | number | No | Zero-based result offset (default 0). |
| `query` | string | No | Optional substring filter on title or summary. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "blog": "business",
  "feed_title": "Business Blog Posts",
  "items": [
    {
      "author": "lfair",
      "guid": "54381 at https://www.ftc.gov",
      "published_at": "Tue, 05 Mar 2019 15:49:47 +0000",
      "summary": "Forum on new forms of financing is strictly business lfair March 5, 2019 | 10:49AM Forum on new forms of financing is strictly business By Lesley Fair When i...",
      "title": "Forum on new forms of financing is strictly business",
      "url": "https://www.ftc.gov/business-guidance/blog/2019/03/forum-new-forms-financing-strictly-business"
    }
  ],
  "limit": 20,
  "offset": 0,
  "source_url": "https://www.ftc.gov/feeds/blog-business.xml",
  "total": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `blog` | Identifier of the requested FTC blog feed, such as 'business'. |
| `feed_title` | Display title of the queried blog feed. |
| `items[].title` | Headline of the blog post. |
| `items[].author` | Username or author credit associated with the post. |
| `items[].published_at` | Publication timestamp in RFC 2822 format with UTC offset. |
| `items[].summary` | Plain-text summary or opening excerpt of the article. |
| `items[].url` | Direct URL to the full blog post on ftc.gov. |
| `items[].guid` | Unique identifier string for the post. |
| `source_url` | The URL of the underlying FTC feed for the specified blog category. |
| `total` | Total count of returned items for the current request. |

### Notes

- Pagination can be controlled using 'limit' (default 20, maximum 100) and zero-based 'offset', or via the 'continuation' token returned from a previous call.
- The 'query' parameter filters articles by matching a substring against either the post title or summary.
- For official enforcement announcements and formal statements rather than blog articles, see [ftc/list-press-releases](list-press-releases.md).
- Data comes from Federal Trade Commission and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ftc/list-blog-posts.json`](../../../catalog/models/ftc/list-blog-posts.json) · Store page: https://www.sandbase.ai/model/ftc/list-blog-posts
