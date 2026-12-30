# Asian Development Bank List News API: pricing, parameters and code examples

`adb/list-news` · data API · Asian Development Bank · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/asian-development-bank.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=adb%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Checking recent ADB press releases, institutional announcements, or blog analysis.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=adb%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=adb%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "adb/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('adb/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("adb/list-news", {});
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
	result, err := c.Run(ctx, "adb/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/adb/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | ADB RSS feed to read: 'news' (press releases) or 'blogs' (Asian Development Blog).  |
| `limit` | number |  | Maximum number of items to return (default 10).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against title and description.  |

## Details

This API retrieves recent news releases or blog posts from the Asian Development Bank's official RSS feeds. It accepts parameters to select the feed type, limit the number of returned articles, and filter results by text keywords. All parameters are optional, defaulting to the latest press releases.

### Use cases

- Monitor official press releases regarding newly approved financing packages and emergency grants.
- Track Asian Development Blog posts covering regional economic analysis and policy commentary.
- Filter development updates by specific countries or sectors using keyword searches.
- Feed recent institutional announcements into an internal research dashboard or news aggregator.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/adb/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed` | string | No | ADB RSS feed to read: 'news' (press releases) or 'blogs' (Asian Development Blog). |
| `limit` | number | No | Maximum number of items to return (default 10). |
| `query` | string | No | Optional case-insensitive keyword filter matched against title and description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed": "news",
  "feed_url": "https://www.adb.org/rss/news",
  "items": [
    {
      "description": "ADB is providing $8 million in emergency grant support to help Tajikistan cope with a surge in fuel prices linked to the conflict in the Middle East.",
      "published_at": "2026-12-23",
      "title": "ADB Provides $8 Million for Tajikistan as Middle East Conflict Drives Up Fuel Prices",
      "url": "https://www.adb.org/news/adb-provides-8-million-tajikistan-middle-east-conflict-drives-fuel-prices"
    }
  ],
  "total_in_feed": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed` | The identifier of the selected feed, such as 'news' or 'blogs'. |
| `feed_url` | The full URL of the source ADB RSS feed being read. |
| `total_in_feed` | The total number of entries available in the underlying RSS source feed. |
| `items` | Array of news releases or blog posts returned by the query. |
| `items[].title` | The headline of the news release or blog post. |
| `items[].description` | A short summary or excerpt of the article content. |
| `items[].published_at` | The publication date in YYYY-MM-DD format. |
| `items[].url` | The direct web link to the complete article on the ADB website. |

### Notes

- The feed parameter accepts either 'news' for official press releases or 'blogs' for Asian Development Blog articles.
- Results default to a maximum of 10 items unless adjusted via the limit parameter.
- Keyword filtering with the query parameter is case-insensitive and matches against both the title and description fields.
- For formal research reports or project data rather than press releases, see [adb/list-publications](list-publications.md) or [adb/list-projects](list-projects.md).
- Data comes from Asian Development Bank and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/adb/list-news.json`](../../../catalog/models/adb/list-news.json) · Store page: https://www.sandbase.ai/model/adb/list-news
