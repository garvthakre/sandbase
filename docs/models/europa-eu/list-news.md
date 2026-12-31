# European Union Official Portal News and Announcements API: pricing, parameters and code examples

`europa-eu/list-news` · data API · European Union Official Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-union-official-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=europa-eu%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring official EU policy announcements, legislative proposals, and newsroom stories.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=europa-eu%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=europa-eu%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "europa-eu/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('europa-eu/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("europa-eu/list-news", {});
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
	result, err := c.Run(ctx, "europa-eu/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/europa-eu/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Zero-based pagination index (default 0).  |
| `limit` | number |  | Maximum number of news articles to return (default 20).  |
| `query` | string |  | Optional case-insensitive keyword filter.  |

## Details

This API retrieves official news articles, press releases, and announcements published on the European Union web portal. Requests accept optional parameters for keyword filtering, pagination index, and page size limits.

### Use cases

- Tracking recent European Commission press releases and regulatory enforcement decisions.
- Filtering official EU announcements by keyword to monitor specific trade or policy developments.
- Ingesting EU policy headlines into internal legal, compliance, or regulatory feeds.
- Archiving public announcements regarding EU institutional programs and international agreements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/europa-eu/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of news articles to return (default 20). |
| `page` | number | No | Zero-based pagination index (default 0). |
| `query` | string | No | Optional case-insensitive keyword filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "items": [
    {
      "category": "Press release",
      "date": "17 December 2026",
      "summary": "The Commission has fined TikTok €1.91 billion for breaching the Digital Services Act by neglecting the harmful impact of its addictive design on the physical...",
      "title": "Commission fines TikTok €1.91 billion for breaching the Digital Services Act",
      "url": "https://ec.europa.eu/commission/presscorner/detail/en/ip_26_2854"
    }
  ],
  "page": 0,
  "source_url": "https://european-union.europa.eu/news-and-events/featured-news_en"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of news items returned in the current response page. |
| `page` | The zero-based index of the current results page. |
| `source_url` | The official European Union web portal URL where the news items are hosted. |
| `items[]` | An array of news articles matching the request parameters. |
| `items[].category` | The publication type or category, such as "Press release". |
| `items[].date` | The publication date of the article, formatted as day, month name, and year. |
| `items[].title` | The headline or title of the news article. |
| `items[].summary` | A brief textual summary or opening excerpt of the news article. |
| `items[].url` | The direct URL to the complete article on the European Commission or EU portal. |

### Notes

- Pagination is zero-based via the page parameter (defaulting to 0), and limit defaults to 20 items per request.
- The query parameter accepts a case-insensitive string to filter news articles by keyword.
- To look up official bodies rather than policy news, use [europa-eu/list-institutions](list-institutions.md).
- Data comes from European Union Official Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/europa-eu/list-news.json`](../../../catalog/models/europa-eu/list-news.json) · Store page: https://www.sandbase.ai/model/europa-eu/list-news
