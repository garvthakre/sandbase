# National Bureau of Statistics of China List Releases Cn API: pricing, parameters and code examples

`stats-gov-cn/list-releases-cn` · data API · National Bureau of Statistics of China · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-bureau-of-statistics-of-china.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stats-gov-cn%2Flist-releases-cn#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Monitoring China macro indicators including CPI, PPI, industrial production, retail sales, and fixed-asset investment in Chinese.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stats-gov-cn%2Flist-releases-cn#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stats-gov-cn%2Flist-releases-cn#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stats-gov-cn/list-releases-cn"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stats-gov-cn/list-releases-cn', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stats-gov-cn/list-releases-cn", {});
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
	result, err := c.Run(ctx, "stats-gov-cn/list-releases-cn", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stats-gov-cn/list-releases-cn` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based index page number (default 1).  |
| `limit` | number |  | Maximum releases to return (default 15, max 50).  |
| `query` | string |  | Optional case-insensitive title filter.  |

## Details

This API retrieves recent Chinese-language statistical releases published on the National Bureau of Statistics of China (NBS) latest releases index. It supports optional pagination parameters and keyword filtering to target specific announcements. The endpoint returns release titles, publication dates, and direct links to the official reports.

### Use cases

- Track new Chinese-language reports on macroeconomic indicators like CPI, PPI, and GDP as soon as they are announced.
- Monitor monthly industrial enterprise profit growth and sector-specific economic performance in mainland China.
- Filter official announcements by keyword to track regional economic developments such as the Yangtze River Delta index.
- Collect direct document URLs to feed automated downstream data extraction pipelines.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stats-gov-cn/list-releases-cn" \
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
      "published_date": "2026-12-28",
      "title": "2025年长三角区域发展指数持续提升 一体化高质量发展扎实推进",
      "url": "https://www.stats.gov.cn/sj/zxfb/202612/t20261227_1966162.html"
    }
  ],
  "page": 1,
  "source_url": "https://www.stats.gov.cn/sj/zxfb/",
  "total": 15
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_count` | The number of release records returned in the current response page. |
| `items` | A list of statistical release records matching the query parameters. |
| `items[].published_date` | The publication date of the release in YYYY-MM-DD format. |
| `items[].title` | The original Chinese-language title or headline of the statistical release. |
| `items[].url` | The direct web URL to the full statistical release article on the NBS website. |
| `page` | The 1-based page number for the current set of results. |
| `source_url` | The NBS web page URL from which the release index was retrieved. |
| `total` | The total count of available releases matching the query criteria. |

### Notes

- Pagination uses 1-based indexing via `page`, with `limit` accepting values between 1 and 50 (defaulting to 15).
- Use the optional `query` parameter to perform case-insensitive text filtering against release titles.
- To retrieve full release contents using the URLs found in this endpoint, use [stats-gov-cn/get-release](get-release.md).
- For reports published in English rather than Chinese, use [stats-gov-cn/list-releases-en](list-releases-en.md).
- Data comes from National Bureau of Statistics of China and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stats-gov-cn/list-releases-cn.json`](../../../catalog/models/stats-gov-cn/list-releases-cn.json) · Store page: https://www.sandbase.ai/model/stats-gov-cn/list-releases-cn
