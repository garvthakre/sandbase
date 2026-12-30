# World Bank Projects, Documents & News Search News API: pricing, parameters and code examples

`worldbank/search-news` · data API · World Bank Projects, Documents & News · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/world-bank-projects-documents-news.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=worldbank%2Fsearch-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring World Bank announcements, funding press releases, and policy news.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=worldbank%2Fsearch-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=worldbank%2Fsearch-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "worldbank/search-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('worldbank/search-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("worldbank/search-news", {});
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
	result, err := c.Run(ctx, "worldbank/search-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/worldbank/search-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of news items to return (default 10).  |
| `query` | string |  | Keyword query (e.g. climate, debt, infrastructure).  |
| `offset` | number |  | Zero-based pagination offset (default 0).  |
| `language` | string |  | Optional language filter (e.g. English, French, Spanish).  |

## Details

This API searches World Bank news, including press releases, feature stories, speeches, briefs, and publications. It accepts optional keyword queries, language filters, and pagination parameters to retrieve matching news items. Responses return summaries, publication timestamps, source links, and total match counts.

### Use cases

- Track official World Bank press releases regarding new international funding decisions.
- Monitor speeches and policy announcements related to specific topics such as climate or sovereign debt.
- Aggregate translated World Bank economic reports and news items by filtering for specific languages.
- Integrate developmental news updates into financial dashboards and regional economic trackers.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/worldbank/search-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `language` | string | No | Optional language filter (e.g. English, French, Spanish). |
| `limit` | number | No | Maximum number of news items to return (default 10). |
| `offset` | number | No | Zero-based pagination offset (default 0). |
| `query` | string | No | Keyword query (e.g. climate, debt, infrastructure). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 10,
  "items": [
    {
      "content_type": "Publication",
      "id": "MDQ2ZDlhNmY4ZmNjMDllZGQwYTdjZWM4NjA4NWY1M2Q4ZjJmNTMzMg2",
      "language": "English",
      "published_at": "2027-04-08T23:00:00Z",
      "summary": "South Asia’s growth is expected to slow in 2026 amid headwinds from global energy market dislocation. Trade reforms could unlock further growth by reducing t...",
      "title": "South Asia Economic Update April 2026",
      "url": "http://www.worldbank.org/en/region/sar/publication/south-asia-economic-update"
    }
  ],
  "source_url": "https://search.worldbank.org/api/v2/news?format=json&rows=10&os=0",
  "total": 59972
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of news items returned in the current response page. |
| `total` | The total number of news items matching the search criteria across all pages. |
| `source_url` | The direct URL to the underlying World Bank API endpoint used to generate the result. |
| `items[].id` | A unique identifier string for the news item or publication. |
| `items[].title` | The headline or title of the news release or publication. |
| `items[].content_type` | The category classification of the news item, such as Publication. |
| `items[].language` | The language in which the news item is published (e.g., English, Spanish). |
| `items[].published_at` | The publication date and time formatted as an ISO 8601 UTC string. |
| `items[].summary` | A short text excerpt or summary of the news release. |
| `items[].url` | The web URL pointing to the full story or publication on the World Bank website. |

### Notes

- Pagination uses zero-based indexing via the `offset` parameter combined with the `limit` parameter (defaulting to 10 items).
- The `language` parameter expects standard language names such as English, French, or Spanish.
- To search project-specific reports and formal operational records instead of news, use the [worldbank/search-documents](search-documents.md) API.
- Data comes from World Bank Projects, Documents & News and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/worldbank/search-news.json`](../../../catalog/models/worldbank/search-news.json) · Store page: https://www.sandbase.ai/model/worldbank/search-news
