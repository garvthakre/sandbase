# UK Financial Conduct Authority Publications Feed API: pricing, parameters and code examples

`fca-org-uk/list-feed` · data API · UK Financial Conduct Authority · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-financial-conduct-authority.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fca-org-uk%2Flist-feed#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Listing or filtering recent FCA press releases, speeches, statements, policy statements, consultation papers, or unauthorised-firm warnings.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fca-org-uk%2Flist-feed#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fca-org-uk%2Flist-feed#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fca-org-uk/list-feed"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fca-org-uk/list-feed', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fca-org-uk/list-feed", {});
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
	result, err := c.Run(ctx, "fca-org-uk/list-feed", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fca-org-uk/list-feed` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | FCA RSS feed to read: 'news' (default), 'publications', or 'warnings' (unauthorised/clone firm alerts).  |
| `limit` | number |  | Maximum number of items to return (default 10).  |
| `query` | string |  | Optional case-insensitive keyword filter applied to item title and summary.  |

## Details

This API retrieves recent updates from the UK Financial Conduct Authority (FCA) RSS feeds, covering news, publications, and consumer warnings. It accepts optional parameters to specify the target feed, set a return limit, and filter results by keyword.

### Use cases

- Monitoring new FCA press releases and enforcement announcements for regulatory tracking.
- Ingesting consumer warnings regarding unauthorised entities or clone firms into fraud prevention systems.
- Tracking newly published policy statements and consultation papers to maintain compliance documentation.
- Searching recent regulatory updates for specific company names or keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fca-org-uk/list-feed" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed` | string | No | FCA RSS feed to read: 'news' (default), 'publications', or 'warnings' (unauthorised/clone firm alerts). |
| `limit` | number | No | Maximum number of items to return (default 10). |
| `query` | string | No | Optional case-insensitive keyword filter applied to item title and summary. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed": "news",
  "feed_url": "https://www.fca.org.uk/news/rss.xml",
  "items": [
    {
      "category": "Press Releases",
      "guid": "180346",
      "published_at": "Wednesday, December 23, 2026 - 10:11",
      "summary": "The FCA is investigating Own Gold Global Limited, which has been offering loan note investments. A loan note or mini-bond usually involves lending money to a...",
      "title": "FCA opens investigation into Own Gold Global Limited",
      "url": "https://www.fca.org.uk/news/press-releases/fca-opens-investigation-own-gold-global-limited"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed` | The name of the FCA RSS feed queried, such as 'news', 'publications', or 'warnings'. |
| `feed_url` | The direct URL of the source FCA RSS feed XML. |
| `items` | Array of feed items matching the selected feed and query parameters. |
| `items[].category` | The classification of the update, such as 'Press Releases' or 'Statements'. |
| `items[].guid` | The unique numerical identifier assigned to the item by the FCA. |
| `items[].published_at` | The publication date and time formatted as a human-readable string (e.g., 'Wednesday, December 23, 2026 - 10:11'). |
| `items[].summary` | A brief text excerpt or synopsis of the article or notice. |
| `items[].title` | The headline or title of the FCA notice. |
| `items[].url` | The direct web link to the full publication on the FCA website. |

### Notes

- The 'feed' parameter accepts 'news' (default), 'publications', or 'warnings'.
- The 'limit' parameter restricts the maximum number of returned items and defaults to 10.
- The 'query' parameter applies a case-insensitive search across both the 'title' and 'summary' fields.
- To retrieve the full article body from an item's URL, use [fca-org-uk/get-page](get-page.md).
- Data comes from UK Financial Conduct Authority and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fca-org-uk/list-feed.json`](../../../catalog/models/fca-org-uk/list-feed.json) · Store page: https://www.sandbase.ai/model/fca-org-uk/list-feed
