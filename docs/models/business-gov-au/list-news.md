# Australian Government Business Portal List News API: pricing, parameters and code examples

`business-gov-au/list-news` · data API · Australian Government Business Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/australian-government-business-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=business-gov-au%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring Australian small business compliance updates, cybersecurity guidance, and government announcements.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=business-gov-au%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=business-gov-au%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "business-gov-au/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('business-gov-au/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("business-gov-au/list-news", {});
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
	result, err := c.Run(ctx, "business-gov-au/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/business-gov-au/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum news items to return (default 25, max 100).  |
| `query` | string |  | Optional case-insensitive headline or slug filter.  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |

## Details

This API returns recent news articles, guidance, and policy updates published on business.gov.au. It accepts optional pagination parameters and an optional text query to filter headlines and URL slugs.

### Use cases

- Monitoring cybersecurity advisories and risk alerts for Australian businesses.
- Tracking official government closure dates, holiday guidance, and operational deadlines.
- Displaying curated government business news in an internal portal or dashboard.
- Filtering announcements by keyword to detect regulatory and compliance changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/business-gov-au/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum news items to return (default 25, max 100). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Optional case-insensitive headline or slug filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 18,
  "items": [
    {
      "slug": "protect-your-business-against-cyber-attacks",
      "title": "Protect your business against cyber attacks",
      "url": "https://business.gov.au/news/protect-your-business-against-cyber-attacks"
    }
  ],
  "limit": 25,
  "offset": 0,
  "source_url": "https://business.gov.au/news",
  "total": 18
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of news articles returned in the current response. |
| `items[]` | A list of news article records matching the request. |
| `items[].slug` | The URL-safe string identifier for the article. |
| `items[].title` | The headline or title of the news publication. |
| `items[].url` | The full HTTPS URL pointing to the article on business.gov.au. |
| `limit` | The maximum number of items requested per page. |
| `offset` | The zero-based index of the first record returned. |
| `source_url` | The source page URL from which the news feed was retrieved. |
| `total` | The total number of news articles available matching the criteria. |

### Notes

- The `limit` parameter defaults to 25 and has a maximum value of 100.
- Pagination is zero-based and managed using the `offset` parameter alongside `total`.
- The `query` parameter applies a case-insensitive search across article titles and slugs.
- To retrieve the full content of an article found via its URL or slug, see [business-gov-au/get-page](get-page.md).
- Data comes from Australian Government Business Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/business-gov-au/list-news.json`](../../../catalog/models/business-gov-au/list-news.json) · Store page: https://www.sandbase.ai/model/business-gov-au/list-news
