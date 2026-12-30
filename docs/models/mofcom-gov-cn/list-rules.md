# MOFCOM laws and regulations List Rules API: pricing, parameters and code examples

`mofcom-gov-cn/list-rules` · data API · MOFCOM laws and regulations · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mofcom-laws-and-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mofcom-gov-cn%2Flist-rules#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Enumerate or find current MOFCOM departmental rules (部门规章) by title; feed url into get_regulation for the consolidated text.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mofcom-gov-cn%2Flist-rules#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mofcom-gov-cn%2Flist-rules#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mofcom-gov-cn/list-rules"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mofcom-gov-cn/list-rules', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mofcom-gov-cn/list-rules", {});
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
	result, err := c.Run(ctx, "mofcom-gov-cn/list-rules", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mofcom-gov-cn/list-rules` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (15 rows per page).  |
| `title_query` | string |  | Optional keyword matched against rule titles (Chinese).  |

## Details

This API retrieves paginated lists of currently effective Chinese Ministry of Commerce (MOFCOM) departmental rules (部门规章) and consolidated texts. It accepts an optional 1-based page number and an optional Chinese keyword to filter regulations by title. Each result includes the regulation title, official article URL, promulgation and effective date notes, and direct download links for DOCX and PDF formats.

### Use cases

- Enumerate all active MOFCOM departmental rules for compliance cataloging.
- Search for specific trade, investment, or commercial regulations using Chinese title keywords.
- Collect official DOCX and PDF document links for automated archival and document management systems.
- Obtain consolidated text URLs to fetch full regulation contents using downstream extraction tools.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mofcom-gov-cn/list-rules" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page number (15 rows per page). |
| `title_query` | string | No | Optional keyword matched against rule titles (Chinese). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "country": "CN",
  "language": "zh",
  "next_page": 2,
  "observed_at_ms": 1798473787392,
  "page": 1,
  "page_count": 11,
  "page_size": 15,
  "records": [
    {
      "art_hash": "960476d904144787afc9f6fc004cd549",
      "downloads": [
        {
          "format": "docx",
          "label": "下载文字版",
          "url": "https://www.mofcom.gov.cn/api-gateway/jpaas-web-server/front/document/download?fileUrl=YW5UzzlvCwcM%2FNHHX%2FtT6Cfm6JZmR2kFHH6jTkxY0hLUZF6xmlH5Kotlj1Tr5FFBEP..."
        }
      ],
      "index": 1,
      "promulgation_note": "(2025年12月15日国家发展改革委、商务部令第37号公布　自2026年2月1日起施行)",
      "title": "鼓励外商投资产业目录（2025年版）",
      "url": "https://www.mofcom.gov.cn/zfxxgk/zc/gz/art/2025/art_960476d904144787afc9f6fc004cd549.html"
    }
  ],
  "title_query": null,
  "total": 152
}
```

### Response fields

| Field | Meaning |
|---|---|
| `page` | The current 1-based page number returned in the response. |
| `page_count` | The total number of available pages based on the current page size. |
| `total` | The total count of matching regulation records across all pages. |
| `records[].title` | The official title of the departmental regulation in simplified Chinese. |
| `records[].promulgation_note` | A text note containing the issuing order number, issuance date, and effective date. |
| `records[].url` | The web URL to the consolidated text of the regulation on the MOFCOM website. |
| `records[].art_hash` | A unique hexadecimal hash string identifying the specific regulation article. |
| `records[].downloads[].format` | The file extension and format of the downloadable file, such as 'docx' or 'pdf'. |
| `records[].downloads[].url` | The direct URL to download the regulation document from MOFCOM servers. |

### Notes

- Results are paginated at a fixed 15 records per page, controlled by the 1-based `page` parameter.
- The `title_query` filter expects simplified Chinese text and returns `null` in the response when omitted.
- The returned `records[].url` value can be passed into [mofcom-gov-cn/get-regulation](get-regulation.md) to retrieve full parsed regulation text.
- Data comes from MOFCOM laws and regulations and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mofcom-gov-cn/list-rules.json`](../../../catalog/models/mofcom-gov-cn/list-rules.json) · Store page: https://www.sandbase.ai/model/mofcom-gov-cn/list-rules
