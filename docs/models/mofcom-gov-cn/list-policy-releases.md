# MOFCOM laws and regulations List Policy Releases API: pricing, parameters and code examples

`mofcom-gov-cn/list-policy-releases` · data API · MOFCOM laws and regulations · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mofcom-laws-and-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mofcom-gov-cn%2Flist-policy-releases#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Latest MOFCOM policy documents in reverse chronological order; feed url into get_regulation for the full text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mofcom-gov-cn%2Flist-policy-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mofcom-gov-cn%2Flist-policy-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mofcom-gov-cn/list-policy-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mofcom-gov-cn/list-policy-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mofcom-gov-cn/list-policy-releases", {});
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
	result, err := c.Run(ctx, "mofcom-gov-cn/list-policy-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mofcom-gov-cn/list-policy-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (15 rows per page).  |

## Details

This API returns paginated lists of policy releases, orders, and public notices from China's Ministry of Commerce (MOFCOM) sorted in reverse chronological order. It takes an optional 1-based page number and provides publication dates, article titles, and source URLs for each document.

### Use cases

- Monitoring newly published MOFCOM announcements regarding import/export quotas and tariffs.
- Collecting article URLs to fetch full regulatory text using [mofcom-gov-cn/get-regulation](get-regulation.md).
- Tracking anti-dumping determinations and trade defense measures issued by China.
- Automating regulatory compliance feeds for Chinese commercial and trade regulations.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mofcom-gov-cn/list-policy-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number (15 rows per page). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "column": "政策发布",
  "country": "CN",
  "language": "zh",
  "next_page": 2,
  "observed_at_ms": 1798473787276,
  "page": 1,
  "page_count": 159,
  "page_size": 15,
  "records": [
    {
      "art_hash": "d86551aa2b0d487e81e85a93eb2c1e3a",
      "date": "2026-12-24",
      "title": "关于公示2027年食糖进口关税配额拟分配企业名单的通知",
      "url": "https://www.mofcom.gov.cn/zwgk/zcfb/art/2026/art_d86551aa2b0d487e81e85a93eb2c1e3a.html"
    }
  ],
  "total": 2373
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number returned. |
| `page_size` | The number of records returned per page, fixed at 15. |
| `page_count` | The total number of available pages. |
| `total` | The total number of policy release records available. |
| `next_page` | The 1-based page number for the next page of results. |
| `observed_at_ms` | Unix timestamp in milliseconds when the page data was recorded. |
| `records[].art_hash` | Unique alphanumeric hash identifier for the article. |
| `records[].date` | Document publication date formatted as YYYY-MM-DD. |
| `records[].title` | Official headline or title of the policy release in Chinese. |
| `records[].url` | Direct URL to the original article on the MOFCOM website. |

### Notes

- Pagination uses 1-based indexing and returns 15 rows per page.
- Records are ordered with the newest announcements first.
- Pass the value of `records[].url` to [mofcom-gov-cn/get-regulation](get-regulation.md) to retrieve the complete article text and metadata.
- Data comes from MOFCOM laws and regulations and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mofcom-gov-cn/list-policy-releases.json`](../../../catalog/models/mofcom-gov-cn/list-policy-releases.json) · Store page: https://www.sandbase.ai/model/mofcom-gov-cn/list-policy-releases
