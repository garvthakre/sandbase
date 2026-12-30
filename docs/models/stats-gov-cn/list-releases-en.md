# National Bureau of Statistics of China List Releases En API: pricing, parameters and code examples

`stats-gov-cn/list-releases-en` · data API · National Bureau of Statistics of China · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-bureau-of-statistics-of-china.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stats-gov-cn%2Flist-releases-en#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Tracking China official macroeconomic press releases in English.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stats-gov-cn%2Flist-releases-en#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stats-gov-cn%2Flist-releases-en#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stats-gov-cn/list-releases-en"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stats-gov-cn/list-releases-en', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stats-gov-cn/list-releases-en", {});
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
	result, err := c.Run(ctx, "stats-gov-cn/list-releases-en", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stats-gov-cn/list-releases-en` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based index page number (default 1).  |
| `limit` | number |  | Maximum releases to return (default 15, max 50).  |
| `query` | string |  | Optional case-insensitive title filter.  |

## Details

This API returns a paginated list of English-language press releases published by the National Bureau of Statistics of China. It accepts optional parameters for pagination and a text query to filter entries by title. Each item provides the publication date, headline, and the original article URL.

### Use cases

- Tracking official Chinese macroeconomic indicators such as industrial production and fixed asset investments.
- Setting up automated alerts for newly published English-language statistical announcements.
- Cataloging historical press release links for academic and financial market research.
- Searching for targeted official releases using specific commodity or economic keywords.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stats-gov-cn/list-releases-en" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum releases to return (default 15, max 50). |
| `page` | number | No | 1-based index page number (default 1). |
| `query` | string | No | Optional case-insensitive title filter. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 15,
  "items": [
    {
      "published_date": "2026-12-24",
      "title": "Market Prices of Important Means of Production in Circulation,December 11-20, 2026",
      "url": "https://www.stats.gov.cn/english/PressRelease/202612/t20261223_1966147.html"
    }
  ],
  "page": 1,
  "source_url": "https://www.stats.gov.cn/english/PressRelease/",
  "total": 15
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of release records returned on the current page. |
| `items[]` | A list of press release objects. |
| `items[].published_date` | The publication date of the press release formatted as YYYY-MM-DD. |
| `items[].title` | The English title or headline of the press release. |
| `items[].url` | The direct web address to the full report on stats.gov.cn. |
| `page` | The 1-based page number of the current response. |
| `source_url` | The website section URL from which the press release list was gathered. |
| `total` | The total count of press releases matching the query criteria. |

### Notes

- Pagination is 1-based via the `page` parameter, and `limit` defaults to 15 with a maximum allowed value of 50.
- The `query` parameter provides case-insensitive text matching against press release titles.
- To extract the full text and tables of an article, use [stats-gov-cn/get-release](get-release.md) with the article URL.
- To view announcements published in Chinese, use [stats-gov-cn/list-releases-cn](list-releases-cn.md).
- Data comes from National Bureau of Statistics of China and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stats-gov-cn/list-releases-en.json`](../../../catalog/models/stats-gov-cn/list-releases-en.json) · Store page: https://www.sandbase.ai/model/stats-gov-cn/list-releases-en
