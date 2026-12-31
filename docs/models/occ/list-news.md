# Office of the Comptroller News Releases API: pricing, parameters and code examples

`occ/list-news` · data API · Office of the Comptroller · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/office-of-the-comptroller.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=occ%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking OCC news releases, Comptroller speeches, congressional testimony, or OCC publications.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=occ%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=occ%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "occ/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('occ/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("occ/list-news", {});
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
	result, err := c.Run(ctx, "occ/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/occ/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed` | string |  | OCC RSS feed to read: news (default), speeches, testimony, or publications.  |
| `limit` | number |  | Maximum items to return (default 10, max 50).  |
| `query` | string |  | Optional case-insensitive keyword filter matched against title, description, and categories.  |

## Details

This API retrieves recent public releases from the Office of the Comptroller of the Currency (OCC), including news releases, speeches, congressional testimony, and publications. Requests can specify which feed to fetch, limit the count of returned items, and optionally filter entries using a keyword query.

### Use cases

- Monitoring newly announced OCC regulatory announcements and policy updates.
- Tracking congressional testimony and public speeches delivered by the Comptroller.
- Filtering OCC publications by specific topics such as capital requirements or mortgage banking.
- Alerting legal and compliance teams to announcements regarding new enforcement actions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/occ/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed` | string | No | OCC RSS feed to read: news (default), speeches, testimony, or publications. |
| `limit` | number | No | Maximum items to return (default 10, max 50). |
| `query` | string | No | Optional case-insensitive keyword filter matched against title, description, and categories. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed": "news",
  "feed_title": "OCC News",
  "items": [
    {
      "author": "Office of the Comptroller of the Currency",
      "categories": [
        "Enforcement Actions"
      ],
      "description": "The Office of the Comptroller of the Currency (OCC) today released enforcement actions for December 2026.",
      "id": "nr-occ-2026-118",
      "published_at": "17 Dec 2026 11:00:00 -0500",
      "title": "OCC Announces Enforcement Actions for December 2026",
      "url": "https://www.occ.gov/news-issuances/news-releases/2026/nr-occ-2026-118.html"
    }
  ],
  "source_url": "https://www.occ.gov/rss/occ_news.xml",
  "total_in_feed": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed` | The feed identifier selected for the request, such as 'news'. |
| `feed_title` | The display name of the retrieved OCC RSS feed. |
| `source_url` | The source XML URL for the requested RSS feed. |
| `total_in_feed` | The total number of items returned in the current response. |
| `items[].id` | The unique document identifier assigned by the OCC. |
| `items[].title` | The headline of the news release, speech, testimony, or publication. |
| `items[].published_at` | The publication timestamp formatted according to RFC 822/2822 with timezone offset. |
| `items[].description` | A brief summary or excerpt of the item's contents. |
| `items[].categories[]` | Topic or industry tags associated with the announcement. |
| `items[].url` | The direct HTTPS link to the full document on the official OCC website. |

### Notes

- The 'feed' parameter accepts 'news' (default), 'speeches', 'testimony', or 'publications'.
- The 'limit' parameter controls the number of items returned, accepting values between 1 and 50 (default is 10).
- The 'query' parameter provides case-insensitive keyword filtering across titles, descriptions, and categories.
- To research official regulatory guidance or legal measures, consider using [occ/list-bulletins](list-bulletins.md) or [occ/search-enforcement-actions](search-enforcement-actions.md).
- Data comes from Office of the Comptroller and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/occ/list-news.json`](../../../catalog/models/occ/list-news.json) · Store page: https://www.sandbase.ai/model/occ/list-news
