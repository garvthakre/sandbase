# CNBC Article API: pricing, parameters and code examples

`cnbc/article` · data API · CNBC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnbc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnbc%2Farticle#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

You have an asset id from search_news, section_articles, tag_articles or most_popular, or a pasted cnbc.com article URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Farticle#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Farticle#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnbc/article", "id": 108577541}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnbc/article', {'id': 108577541})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnbc/article", {
  "id": 108577541
});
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
	result, err := c.Run(ctx, "cnbc/article", sandbase.Params{
		"id": 108577541,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnbc/article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | number |  | CNBC asset id (search_news results[].id).  |
| `url` | string |  | Article URL (https://www.cnbc.com/2026/09/22/....html) or its path.  |

## Details

The CNBC Article API retrieves full metadata and content for a single CNBC article using either its numeric asset ID or article URL. The response provides the headline, summary, publication dates, section, author details, associated tags, lead image, and the plain-text article body. It also flags whether the content is marked as premium CNBC Pro material.

### Use cases

- Displaying full article text and lead images in a custom financial news reader.
- Extracting plain-text bodies for natural language processing and sentiment analysis on financial news.
- Resolving article details and tags from IDs collected via discovery feeds or search endpoints.
- Auditing article revisions and publication timing using standardized timestamps.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnbc/article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": 108577541}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | number | No | CNBC asset id (search_news results[].id). |
| `url` | string | No | Article URL (https://www.cnbc.com/2026/09/22/....html) or its path. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "authors": [
    {
      "id": 107189829,
      "name": "Lim Hui Jie",
      "url": "https://www.cnbc.com/lim-hui-jie/"
    }
  ],
  "body_text": "U.S. President Donald Trump has called the Federal Reserve the country's \"most dangerous enemy,\" as he renewed his calls for lower interest rates. On Sunday ...",
  "brand": "cnbc",
  "date_last_published": "2026-12-28T02:29:02+0000",
  "date_modified": "2026-12-28T02:29:02+0000",
  "date_published": "2026-12-28T02:28:16+0000",
  "description": "\"The Federal Reserve, not China, Russia, or anyone else, is our Country's biggest and most dangerous enemy\": Trump",
  "headline": "The Federal Reserve is the 'most dangerous enemy' of the U.S., Trump says, calling for lower rates ",
  "id": 108577541,
  "image": {
    "caption": "US President Donald Trump, center, after signing a bill during a Made in America Grown in America event at the Mar-a-Lago Club in Palm Beach, Florida, US, on...",
    "height": 2667,
    "url": "https://image.cnbcfm.com/api/v1/image/108577075-1798065667536-gettyimages-2310650504-TRUMP_FARM_BILL.jpeg?v=1798065702",
    "width": 4000
  },
  "native": false,
  "observed_at_ms": 1798442307144,
  "premium": false,
  "related_tags": [
    {
      "id": 105056584,
      "name": "Interest Rates",
      "type": "tag",
      "url": "https://www.cnbc.com/search/?query=Interest%20Rates"
    }
  ],
  "section": {
    "id": 10000113,
    "title": "Politics & Policy",
    "url": "https://www.cnbc.com/politics/"
  },
  "source_organizations": [
    "CNBC.com"
  ],
  "summary": "\"The Federal Reserve, not China, Russia, or anyone else, is our Country's biggest and most dangerous enemy\": Trump",
  "ticker_symbols": [],
  "title": "The Federal Reserve is the 'most dangerous enemy' of the U.S., Trump says, calling for lower rates ",
  "type": "cnbcnewsstory",
  "url": "https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier for the CNBC asset. |
| `headline` | The primary editorial headline of the article. |
| `body_text` | The full editorial article content formatted as plain text. |
| `date_published` | The original publication timestamp in ISO 8601 format with timezone offset. |
| `premium` | A boolean indicating if the article is restricted CNBC Pro content. |
| `authors[].name` | The full name of an author credited on the article. |
| `image.url` | Direct URL to the promotional lead image asset. |
| `section.title` | The name of the CNBC editorial section the article belongs to. |
| `related_tags[].name` | The text label of a topic or category tag linked to the article. |
| `ticker_symbols` | An array of stock ticker symbols mentioned or tagged in the article. |

### Notes

- Articles can be looked up either by a numeric `id` or a full CNBC `url` string.
- Asset IDs can be discovered using listing endpoints such as [cnbc/search-news](search-news.md) or [cnbc/most-popular](most-popular.md).
- For articles where `premium` is true, the `body_text` field only returns the text preview accessible without subscriber authentication.
- Data comes from CNBC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnbc/article.json`](../../../catalog/models/cnbc/article.json) · Store page: https://www.sandbase.ai/model/cnbc/article
