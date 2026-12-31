# Statistics Poland News Releases API: pricing, parameters and code examples

`stat-gov-pl/list-news` · data API · Statistics Poland · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/statistics-poland.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stat-gov-pl%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring latest official statistical publications and press releases from Statistics Poland.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stat-gov-pl%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stat-gov-pl%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stat-gov-pl/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stat-gov-pl/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stat-gov-pl/list-news", {});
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
	result, err := c.Run(ctx, "stat-gov-pl/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stat-gov-pl/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of news items to return (default 15).  |
| `query` | string |  | Optional case-insensitive substring filter applied to item title or description.  |

## Details

This API retrieves recent English-language statistical news releases and publication announcements from Statistics Poland (GUS). It accepts an optional item limit and an optional search string to filter news by keyword.

### Use cases

- Monitoring new macroeconomic, agricultural, and demographic data releases from Poland.
- Triggering automated alerts when official statistical reports on specific topics are published.
- Displaying a live feed of official Polish statistical announcements on research portals.
- Tracking publication dates and direct URLs for new government statistical reports.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stat-gov-pl/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of news items to return (default 15). |
| `query` | string | No | Optional case-insensitive substring filter applied to item title or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_url": "https://stat.gov.pl/rss/en/3/3.xml",
  "items": [
    {
      "published_at": "Wed, 23 Dec 2026 12:36:00 +0100",
      "summary": "Imprisoned in remand centres or prisons",
      "title": "Imprisoned in remand centres or prisons",
      "url": "https://stat.gov.pl/en/topics/justice/justice/imprisoned-in-remand-centres-or-prisons,2,1.html"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_url` | The official Statistics Poland RSS feed URL from which the announcements were fetched. |
| `items` | List of recent news announcements and release items. |
| `items[].published_at` | Publication date and time formatted according to RFC 2822 with timezone offset. |
| `items[].summary` | Brief summary or excerpt describing the contents of the publication. |
| `items[].title` | Title or headline of the news release. |
| `items[].url` | Direct URL to the full news release or report on the Statistics Poland website. |

### Notes

- The `limit` parameter defines the maximum number of items returned, defaulting to 15 if omitted.
- The `query` parameter applies a case-insensitive substring filter to both `title` and `summary` fields.
- To look up and download the raw statistical data referenced in these news releases, use [stat-gov-pl/search-variables](search-variables.md) and [stat-gov-pl/get-variable-data](get-variable-data.md).
- Data comes from Statistics Poland and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stat-gov-pl/list-news.json`](../../../catalog/models/stat-gov-pl/list-news.json) · Store page: https://www.sandbase.ai/model/stat-gov-pl/list-news
