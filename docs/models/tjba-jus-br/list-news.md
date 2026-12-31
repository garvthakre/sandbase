# TJBA News and Press Releases API: pricing, parameters and code examples

`tjba-jus-br/list-news` · data API · TJBA · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tjba.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tjba-jus-br%2Flist-news#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring recent Bahia State Court of Justice news, rulings highlights, and institutional press releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tjba-jus-br%2Flist-news#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tjba-jus-br%2Flist-news#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tjba-jus-br/list-news"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tjba-jus-br/list-news', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tjba-jus-br/list-news", {});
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
	result, err := c.Run(ctx, "tjba-jus-br/list-news", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tjba-jus-br/list-news` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum number of news items to return (default 15, max 50).  |
| `category` | string |  | Optional case-insensitive category filter (e.g. Notícias, Destaque, TV).  |

## Details

This API returns the latest official news articles, ruling summaries, and institutional announcements published by the Bahia State Court of Justice (TJBA). It accepts optional parameters to filter results by category and adjust the returned item count. Responses provide article metadata, author names, publication dates, summaries, and direct portal links.

### Use cases

- Tracking official press releases and administrative updates from the Bahia State Court of Justice.
- Monitoring highlighted judicial rulings featured by the court's communications department.
- Filtering state court news by specific media categories such as TV or featured items.
- Aggregating regional Brazilian judiciary announcements into legal compliance and research dashboards.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tjba-jus-br/list-news" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Optional case-insensitive category filter (e.g. Notícias, Destaque, TV). |
| `limit` | number | No | Maximum number of news items to return (default 15, max 50). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_title": "Tribunal de Justiça do Estado da Bahia",
  "feed_url": "https://www.tjba.jus.br/portal",
  "items": [
    {
      "author": "Ailton Sena de Jesus",
      "categories": [
        "Destaque"
      ],
      "content": "A Terceira Câmara Cível do Tribunal de Justiça da Bahia (TJBA) determinou que um aplicativo de transporte indenize, por danos morais, um motorista atingido p...",
      "guid": "https://www.tjba.jus.br/portal/?p=212453",
      "published_at": "Mon, 28 Dec 2026 13:00:00 +0000",
      "summary": "A Terceira Câmara Cível do Tribunal de Justiça da Bahia (TJBA) determinou que um aplicativo de transporte indenize, por danos morais, um motorista atingido p...",
      "title": "TJBA condena aplicativo de transporte a indenizar em R$ 15 mil motorista vítima de assalto",
      "url": "https://www.tjba.jus.br/portal/tjba-condena-aplicativo-de-transporte-a-indenizar-em-r-15-mil-motorista-vitima-de-assalto/"
    }
  ],
  "last_build_date": "Sun, 27 Dec 2026 13:21:58 +0000",
  "total": 15
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_title` | The official name of the court portal news feed. |
| `last_build_date` | The timestamp when the news feed was last updated, formatted as an RFC 822 date string. |
| `total` | The total number of news items returned in the current response. |
| `items[].title` | The headline of the news article or press release. |
| `items[].author` | The reporter or press office contributor who wrote the post. |
| `items[].categories` | An array of editorial tags assigned to the article, such as Notícias or Destaque. |
| `items[].published_at` | The publication date and time formatted according to RFC 822 with timezone offset. |
| `items[].summary` | A short excerpt or lead paragraph of the news article, which may be null. |
| `items[].content` | The primary text body or extended snippet of the news item, which may be null. |
| `items[].url` | The canonical web link to the complete article on the TJBA portal. |

### Notes

- The `limit` parameter specifies the maximum number of items to return, ranging from 1 to 50 with a default of 15.
- The `category` filter is case-insensitive and checks against article tag values.
- Multimedia announcements or short notices may have null values for `content` and `summary`.
- To search actual court jurisprudence and full ruling texts instead of press releases, use [tjba-jus-br/search-decisions](search-decisions.md).
- Data comes from TJBA and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tjba-jus-br/list-news.json`](../../../catalog/models/tjba-jus-br/list-news.json) · Store page: https://www.sandbase.ai/model/tjba-jus-br/list-news
