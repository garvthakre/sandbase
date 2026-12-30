# Financial Supervisory Service of Korea List English Press Releases API: pricing, parameters and code examples

`fss-or-kr/list-english-press-releases` · data API · Financial Supervisory Service of Korea · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/financial-supervisory-service-of-korea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fss-or-kr%2Flist-english-press-releases#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading official English-language announcements and market statistics published by Korea's Financial Supervisory Service.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fss-or-kr%2Flist-english-press-releases#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fss-or-kr%2Flist-english-press-releases#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fss-or-kr/list-english-press-releases"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fss-or-kr/list-english-press-releases', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fss-or-kr/list-english-press-releases", {});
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
	result, err := c.Run(ctx, "fss-or-kr/list-english-press-releases", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fss-or-kr/list-english-press-releases` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1, 10 items per page).  |
| `query` | string |  | Optional English keyword search query (passed to FSS searchWrd).  |

## Details

This API lists and searches English-language press releases published by the Financial Supervisory Service of Korea (FSS board B0000211), ordered newest first. It accepts an optional keyword query and an optional 1-based page number, returning article metadata including titles, publication dates, categories, and direct links.

### Use cases

- Tracking official English-language regulatory updates and supervisory notices from South Korea's financial authorities.
- Retrieving regular market statistics such as foreign investor stock and bond flows or domestic bank delinquency rates.
- Searching past Korean regulatory press releases by keyword to support compliance and risk reviews.
- Collecting FSS post IDs (`ntt_id`) to retrieve full announcement contents or attachments in downstream workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fss-or-kr/list-english-press-releases" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number (default 1, 10 items per page). |
| `query` | string | No | Optional English keyword search query (passed to FSS searchWrd). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "item_count": 10,
  "items": [
    {
      "category": "Financial investment",
      "doc_type": "Data",
      "ntt_id": "250551",
      "published_date": "2026-12-18",
      "title": "Foreign Investors' Stock and Bond Investment, November 2026",
      "url": "https://www.fss.or.kr/eng/bbs/B0000211/view.do?nttId=250551&menuNo=400010&pageIndex=1"
    }
  ],
  "page": 1,
  "source_url": "https://www.fss.or.kr/eng/bbs/B0000211/list.do?menuNo=400010&pageIndex=1",
  "total": 2169
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | Current 1-based page number of the result set. |
| `item_count` | Number of press releases returned on the current page. |
| `total` | Total number of press releases matching the query across all pages. |
| `source_url` | Direct URL to the FSS website listing page corresponding to the request. |
| `items[].ntt_id` | Unique post identifier string assigned by the FSS board. |
| `items[].title` | Headline of the press release in English. |
| `items[].category` | Financial sector or subject classification for the release, such as 'Bank' or 'Financial investment'. |
| `items[].doc_type` | Document classification assigned to the release, such as 'Data'. |
| `items[].published_date` | Publication date of the press release in YYYY-MM-DD format. |
| `items[].url` | Web link to view the full press release on the official FSS Korea portal. |

### Notes

- Results are paginated in batches of 10 items per page using the 1-based `page` parameter.
- The `query` parameter performs an English keyword search matching the FSS search input.
- To read Korean-language releases rather than English translations, use [fss-or-kr/list-press-releases](list-press-releases.md).
- Data comes from Financial Supervisory Service of Korea and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fss-or-kr/list-english-press-releases.json`](../../../catalog/models/fss-or-kr/list-english-press-releases.json) · Store page: https://www.sandbase.ai/model/fss-or-kr/list-english-press-releases
