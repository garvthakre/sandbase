# CNBC Most Popular API: pricing, parameters and code examples

`cnbc/most-popular` · data API · CNBC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cnbc.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cnbc%2Fmost-popular#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

What is trending on CNBC right now.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fmost-popular#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cnbc%2Fmost-popular#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cnbc/most-popular"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cnbc/most-popular', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cnbc/most-popular", {});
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
	result, err := c.Run(ctx, "cnbc/most-popular", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cnbc/most-popular` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Optional Parse.ly section name exactly as CNBC labels it, case-sensitive (e.g. Politics, Markets, Technology, Business); empty for the site-wide ranking. Lower-case slugs return no ranking. Pattern:…  |

## Details

This API returns CNBC's currently trending and most-popular articles based on real-time readership, either site-wide or for a specified section. It accepts an optional case-sensitive section tag, such as "Politics" or "Markets". Supplying an empty tag or empty object returns the top stories across the entire site.

### Use cases

- Displaying a real-time "Trending on CNBC" news widget on a trading or research portal.
- Identifying stock ticker symbols that are currently receiving elevated public attention in financial news.
- Monitoring top political and macroeconomic stories gaining reader traction.
- Selecting high-traffic news items to feature in daily market newsletters.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cnbc/most-popular" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `tag` | string | No | Optional Parse.ly section name exactly as CNBC labels it, case-sensitive (e.g. Politics, Markets, Technology, Business); empty for the site-wide ranking. Lower-case slugs return no ranking. Pattern: ^[A-Za-z0-9][A-Za-z0-9 &-]{0,39}$/^$. |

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
  "count": 5,
  "observed_at_ms": 1798437225736,
  "tag": ""
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[]` | List of currently trending articles ordered by reader popularity. |
| `articles[].headline` | The article title. |
| `articles[].date_published` | The original publication date and time in ISO 8601 format with timezone offset. |
| `articles[].section.title` | The primary section category assigned to the article, such as "Politics & Policy" or "Tech". |
| `articles[].ticker_symbols[]` | Stock ticker symbols tagged within the article. |
| `articles[].premium` | Boolean flag indicating whether the article requires a paid subscription to view. |
| `count` | The number of article records returned in the response. |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the ranking snapshot was recorded. |
| `tag` | The section filter applied to the ranking, or an empty string for site-wide results. |

### Notes

- The `tag` parameter is case-sensitive (e.g., "Politics", "Technology"); lowercase values will return no results.
- Leave `tag` empty or pass an empty request body `{}` to get site-wide trending stories.
- To retrieve the full body content for an item, provide `articles[].id` to [cnbc/article](article.md).
- For chronologically ordered coverage rather than traffic rankings, use [cnbc/section-articles](section-articles.md).
- Data comes from CNBC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cnbc/most-popular.json`](../../../catalog/models/cnbc/most-popular.json) · Store page: https://www.sandbase.ai/model/cnbc/most-popular
