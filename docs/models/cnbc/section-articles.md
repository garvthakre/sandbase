# CNBC Section Articles API: pricing, parameters and code examples

`cnbc/section-articles` · data API · CNBC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnbc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnbc%2Fsection-articles#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse a section feed; take the section id from an article's section or pass the path such as /politics/.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fsection-articles#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fsection-articles#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnbc/section-articles", "section_id": 10000113}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnbc/section-articles', {'section_id': 10000113})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnbc/section-articles", {
  "section_id": 10000113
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
	result, err := c.Run(ctx, "cnbc/section-articles", sandbase.Params{
		"section_id": 10000113,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnbc/section-articles` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `path` | string |  | cnbc.com section path such as /politics/ or /markets/ (a full URL is accepted). Pattern: ^(https?://(www\.)?cnbc\.com)?/[a-z0-9][a-z0-9/-]*/$.  |
| `offset` | number |  | Offset.  |
| `page_size` | number |  | Page size.  |
| `section_id` | number |  | CNBC section id, e.g. 10000113 (Politics & Policy).  |

## Details

Returns recent articles and media assets published in a specific CNBC section or franchise, sorted from newest to oldest. Requests require either a numeric section ID or a valid cnbc.com section path URL. Results support offset-based pagination to retrieve older section content.

### Use cases

- Populating a dedicated category feed such as Politics or Markets on a news aggregator.
- Tracking new articles from a section ID extracted from a specific story using [cnbc/article](article.md).
- Monitoring stock tickers tagged in recently published industry news sections.
- Archiving published section headlines and author attributions on a regular schedule.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnbc/section-articles" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"section_id": 10000113}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `offset` | number | No | Offset. |
| `page_size` | number | No | Page size. |
| `path` | string | No | cnbc.com section path such as /politics/ or /markets/ (a full URL is accepted). Pattern: ^(https?://(www\.)?cnbc\.com)?/[a-z0-9][a-z0-9/-]*/$. |
| `section_id` | number | No | CNBC section id, e.g. 10000113 (Politics & Policy). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "authors": [
        {
          "name": "Lim Hui Jie",
          "url": "https://www.cnbc.com/lim-hui-jie/"
        }
      ],
      "date_last_published": "2026-12-28T02:29:02+0000",
      "date_published": "2026-12-28T02:28:16+0000",
      "description": "\"The Federal Reserve, not China, Russia, or anyone else, is our Country's biggest and most dangerous enemy\": Trump",
      "headline": "The Federal Reserve is the 'most dangerous enemy' of the U.S., Trump says, calling for lower rates ",
      "id": 108577541,
      "image_url": "https://image.cnbcfm.com/api/v1/image/108577075-1798065667536-gettyimages-2310650504-TRUMP_FARM_BILL.jpeg?v=1798065702",
      "premium": false,
      "section": {
        "id": 10000113,
        "title": "Politics & Policy",
        "url": "https://www.cnbc.com/politics/"
      },
      "ticker_symbols": [],
      "type": "cnbcnewsstory",
      "url": "https://www.cnbc.com/2026/12/28/trump-fed-rates-inflation-warsh.html",
      "video": null
    }
  ],
  "next_offset": 20,
  "observed_at_ms": 1798442310533,
  "offset": 0,
  "page_size": 20,
  "section": {
    "date_last_published": "2026-12-28T04:01:19+0000",
    "id": 10000113,
    "tag_name": "Politics",
    "title": "Politics & Policy",
    "type": "franchise",
    "url": "https://www.cnbc.com/politics/"
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[].id` | Unique integer identifier for the published article or asset. |
| `articles[].headline` | Title of the article as published on the site. |
| `articles[].date_published` | Original publication timestamp in ISO 8601 format with timezone offset. |
| `articles[].authors[].name` | Full name of the contributing journalist or author. |
| `articles[].premium` | Boolean indicating whether the content requires a subscription to read. |
| `articles[].ticker_symbols` | List of stock ticker symbols associated with the article, such as NVDA. |
| `next_offset` | Integer offset value to supply in the next request to fetch the subsequent page of results. |
| `section.id` | Numeric identifier of the queried section. |

### Notes

- Identify the section using either a numeric `section_id` or a `path` string formatted as a relative path like `/politics/` or a full URL.
- Pagination is controlled using `offset` and `page_size`, and subsequent pages can be fetched using the returned `next_offset` value.
- To look up articles by topic keyword rather than section hierarchy, use [cnbc/tag-articles](tag-articles.md).
- Data comes from CNBC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnbc/section-articles.json`](../../../catalog/models/cnbc/section-articles.json) · Store page: https://www.sandbase.ai/model/cnbc/section-articles
