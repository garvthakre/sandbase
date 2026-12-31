# Banca d'Italia News & Publications API: pricing, parameters and code examples

`bancaditalia-it/list-news` · data API · Banca d'Italia · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/banca-d-italia.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=bancaditalia-it%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

To monitor recent Banca d'Italia announcements, statistical releases, speeches, and regulatory publications, or find article URLs to read with read_article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=bancaditalia-it%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=bancaditalia-it%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "bancaditalia-it/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('bancaditalia-it/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("bancaditalia-it/list-news", {});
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
	result, err := c.Run(ctx, "bancaditalia-it/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/bancaditalia-it/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Feed language: 'en' (default) or 'it'.  |
| `limit` | number |  | Maximum number of items to return (default 20, max 100).  |
| `query` | string |  | Optional case-insensitive substring filter on item title or description.  |
| `category` | string |  | Optional case-insensitive substring filter on the RSS category path (e.g. 'notizia', 'pubblicazioni', 'cambio').  |

## Details

This API retrieves items from the official Banca d'Italia RSS feed, including press releases, exchange rate announcements, speeches, and publications. It returns article titles, publication dates, category paths, and direct URLs in English or Italian. Requests can be filtered using optional category substrings, keyword queries, and item limits.

### Use cases

- Track official press releases, speeches, and publications issued by the Bank of Italy.
- Monitor daily publication of Euro foreign exchange reference rate bulletins.
- Filter central bank updates by specific website category paths or search terms.
- Collect recent article URLs for downstream parsing and full-text retrieval.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/bancaditalia-it/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional case-insensitive substring filter on the RSS category path (e.g. 'notizia', 'pubblicazioni', 'cambio'). |
| `lang` | string | No | Feed language: 'en' (default) or 'it'. |
| `limit` | number | No | Maximum number of items to return (default 20, max 100). |
| `query` | string | No | Optional case-insensitive substring filter on item title or description. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "feed_title": "Bank of Italy",
  "feed_url": "https://www.bancaditalia.it/util/index.rss.html?lingua=en",
  "items": [
    {
      "category": "/compiti/operazioni-cambi/cambio/",
      "description": null,
      "guid": "2cf541c3-b1a2-4f7a-b2cc-ced98786d792",
      "published_at": "Mon, 28 Dec 2026 15:06:24 GMT",
      "title": "Euro foreign exchange reference rates as of 28 Dec 2026",
      "url": "https://www.bancaditalia.it/compiti/operazioni-cambi/cambio/cambi_rif_20261228?com.dotmarketing.htmlpage.language=1"
    }
  ],
  "lang": "en",
  "published_at": "Mon, 28 Dec 2026 15:06:24 GMT"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of news items returned in the response. |
| `feed_title` | The title of the Bank of Italy RSS feed. |
| `feed_url` | The source URL of the queried RSS feed. |
| `lang` | The feed language code, either 'en' or 'it'. |
| `published_at` | The timestamp indicating when the overall feed was last published, formatted as an RFC 822 date string. |
| `items[].category` | The website path indicating the topic or section category of the news item. |
| `items[].guid` | The unique identifier assigned to the news item. |
| `items[].published_at` | The date and time the news item was published, formatted as an RFC 822 date string. |
| `items[].title` | The headline or title of the news item. |
| `items[].url` | The direct web URL to the original article or announcement. |

### Notes

- The `limit` parameter controls the number of returned items, defaulting to 20 with a maximum of 100.
- The `category` and `query` parameters perform case-insensitive substring matching against item paths, titles, and descriptions.
- Article URLs returned in `items[].url` can be passed to [bancaditalia-it/read-article](read-article.md) to extract full article content.
- Data comes from Banca d'Italia and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/bancaditalia-it/list-news.json`](../../../catalog/models/bancaditalia-it/list-news.json) · Store page: https://www.sandbase.ai/model/bancaditalia-it/list-news
