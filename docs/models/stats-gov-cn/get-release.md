# National Bureau of Statistics of China Get Release API: pricing, parameters and code examples

`stats-gov-cn/get-release` · data API · National Bureau of Statistics of China · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/national-bureau-of-statistics-of-china.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=stats-gov-cn%2Fget-release#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full statistical commentary and data narrative of a release returned by list_releases_cn or list_releases_en.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=stats-gov-cn%2Fget-release#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=stats-gov-cn%2Fget-release#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "stats-gov-cn/get-release", "url": "https://www.stats.gov.cn/sj/zxfb/202612/t20261215_1966084.html"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('stats-gov-cn/get-release', {'url': 'https://www.stats.gov.cn/sj/zxfb/202612/t20261215_1966084.html'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("stats-gov-cn/get-release", {
  "url": "https://www.stats.gov.cn/sj/zxfb/202612/t20261215_1966084.html"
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
	result, err := c.Run(ctx, "stats-gov-cn/get-release", sandbase.Params{
		"url": "https://www.stats.gov.cn/sj/zxfb/202612/t20261215_1966084.html",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/stats-gov-cn/get-release` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full https://www.stats.gov.cn/...html URL or relative path starting with /.  |

## Details

This API retrieves full text content and metadata from a specific release page on China's National Bureau of Statistics website (stats.gov.cn). It accepts a complete page URL or a relative site path and returns the headline, release date, body text, and total paragraph count. Use it to extract the full narrative and statistical commentary for pages identified through listing endpoints.

### Use cases

- Read the detailed economic narrative behind newly published monthly GDP, CPI, or industrial production numbers.
- Extract the full Chinese or English text of official statements for natural language processing and sentiment analysis.
- Archive official press release texts alongside their release timestamps for historical record-keeping.
- Fetch complete article contents using release URLs discovered via [stats-gov-cn/list-releases-cn](list-releases-cn.md) or [stats-gov-cn/list-releases-en](list-releases-en.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/stats-gov-cn/get-release" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.stats.gov.cn/sj/zxfb/202612/t20261215_1966084.html"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full https://www.stats.gov.cn/...html URL or relative path starting with /. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "（2026年12月15日）\n\n国家统计局\n\n11月份，在以习近平同志为核心的党中央坚强领导下，各地区各部门认真贯彻落实党中央和国务院决策部署，坚持稳中求进工作总基调，扎实推动高质量发展，生产供给平稳增长，市场销售规模扩大，对外贸易快速增长，就业物价总体稳定，新质生产力引领带动作用增强，国民经济运行总体平稳，动能向...",
  "paragraph_count": 95,
  "published_at": "2026/12/15 10:00",
  "source": null,
  "source_url": "https://www.stats.gov.cn/sj/zxfb/202612/t20261215_1966084.html",
  "title": "11月份经济运行总体平稳 向新向优态势明显"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Headline of the official release as a string. |
| `published_at` | Publication timestamp formatted as YYYY/MM/DD HH:MM. |
| `source` | Attributed publication source or department, or null if not explicitly declared on the page. |
| `source_url` | Full canonical URL of the parsed release page. |
| `paragraph_count` | Total count of text paragraphs extracted from the release body. |
| `body_text` | Complete body text of the statistical release with paragraphs separated by double newlines. |

### Notes

- The `url` input accepts either a full URL starting with `https://www.stats.gov.cn/` or a relative path beginning with `/`.
- The `source` field may return `null` if the target page does not identify an issuing sub-department or external source.
- Retrieve target URLs for this endpoint using [stats-gov-cn/list-releases-cn](list-releases-cn.md) for Chinese articles or [stats-gov-cn/list-releases-en](list-releases-en.md) for English articles.
- Data comes from National Bureau of Statistics of China and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/stats-gov-cn/get-release.json`](../../../catalog/models/stats-gov-cn/get-release.json) · Store page: https://www.sandbase.ai/model/stats-gov-cn/get-release
