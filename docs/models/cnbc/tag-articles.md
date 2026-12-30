# CNBC Tag Articles API: pricing, parameters and code examples

`cnbc/tag-articles` · data API · CNBC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnbc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnbc%2Ftag-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Follow a person or topic page; take the tag URL from article related_tags or a cnbc.com topic URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Ftag-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Ftag-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnbc/tag-articles", "tag_url": "/donald-trump/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnbc/tag-articles', {'tag_url': '/donald-trump/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnbc/tag-articles", {
  "tag_url": "/donald-trump/"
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
	result, err := c.Run(ctx, "cnbc/tag-articles", sandbase.Params{
		"tag_url": "/donald-trump/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnbc/tag-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `tag_id` | number |  | CNBC tag id, e.g. 10000329 (Donald J. Trump).  |
| `tag_url` | string |  | Topic path such as /donald-trump/ (a full URL is accepted). Pattern: ^(https?://(www\.)?cnbc\.com)?/[a-z0-9][a-z0-9/-]*/$.  |

## Details

This API returns news articles and media assets tagged with a specific CNBC person, topic, or company page, sorted newest first. Requests require either a numeric tag identifier or a tag path/URL, with an optional page number for pagination. Responses contain tag details, pagination state, and up to 20 articles per page.

### Use cases

- Track recent media coverage and statements related to a specific political or business figure.
- Populate automated topic-specific feeds based on tag URLs extracted from article metadata.
- Collect ticker symbols linked to coverage within a specific industry or entity tag.
- Archive historical article headlines, publication timestamps, and authors associated with a subject.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnbc/tag-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"tag_url": "/donald-trump/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page. |
| `tag_id` | number | No | CNBC tag id, e.g. 10000329 (Donald J. Trump). |
| `tag_url` | string | No | Topic path such as /donald-trump/ (a full URL is accepted). Pattern: ^(https?://(www\.)?cnbc\.com)?/[a-z0-9][a-z0-9/-]*/$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "authors": [
        {
          "name": "Jenni Reid",
          "url": "https://www.cnbc.com/jenni-reid/"
        }
      ],
      "date_last_published": "2026-12-28T07:18:14+0000",
      "date_published": "2026-12-28T07:16:04+0000",
      "description": null,
      "headline": "Trump says U.S. launched a ‘precision strike’ against Cuba",
      "id": 108577579,
      "image_url": "https://image.cnbcfm.com/api/v1/image/108571358-1797372561234-gettyimages-2310069596-0d6a4177_g0nl3bbh.jpeg?v=1797372882",
      "premium": false,
      "section": {
        "id": 10000113,
        "title": "Politics & Policy",
        "url": "https://www.cnbc.com/politics/"
      },
      "ticker_symbols": [],
      "type": "cnbcnewsstory",
      "url": "https://www.cnbc.com/2026/12/28/cuba-precision-strike-trump-missile.html",
      "video": null
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798442315884,
  "page": 1,
  "tag": {
    "description": "Donald Trump is the U.S. president",
    "id": 10000329,
    "name": "Donald J. Trump",
    "type": "person",
    "url": "https://www.cnbc.com/donald-trump/"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[].id` | Unique numeric identifier for the CNBC article. |
| `articles[].headline` | Title of the article. |
| `articles[].date_published` | Timestamp indicating when the article was first published, in ISO 8601 format with timezone offset. |
| `articles[].premium` | Boolean indicating whether the content is restricted to premium subscribers. |
| `articles[].section.title` | Name of the site section that published the article, such as Politics & Policy or Metals. |
| `articles[].ticker_symbols[]` | Financial market or commodity ticker symbol tagged in the article. |
| `tag.name` | Display name of the person, company, or topic page. |
| `tag.type` | Classification of the tag entity, such as person. |
| `next_page` | Page number to use in subsequent requests to retrieve the next 20 articles. |

### Notes

- You can identify the tag using either `tag_id` or `tag_url`; `tag_url` accepts both path strings like `/donald-trump/` and full cnbc.com URLs.
- Results are paginated with 20 items per page, ordered from newest to oldest publication date.
- To retrieve the complete body text and extended metadata for an individual story, query [cnbc/article](article.md) using the article URL or ID.
- For broad topic streams organized by website hierarchy rather than tags, use [cnbc/section-articles](section-articles.md).
- Data comes from CNBC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnbc/tag-articles.json`](../../../catalog/models/cnbc/tag-articles.json) · Store page: https://www.sandbase.ai/model/cnbc/tag-articles
