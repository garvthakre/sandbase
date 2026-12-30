# MOFCOM laws and regulations Get Regulation API: pricing, parameters and code examples

`mofcom-gov-cn/get-regulation` · data API · MOFCOM laws and regulations · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mofcom-laws-and-regulations.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mofcom-gov-cn%2Fget-regulation#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Full text of a MOFCOM order, rule, announcement or notice given its article URL from search_regulations, list_rules or list_policy_releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mofcom-gov-cn%2Fget-regulation#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mofcom-gov-cn%2Fget-regulation#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mofcom-gov-cn/get-regulation", "url": "https://www.mofcom.gov.cn/zfxxgk/zc/gz/art/2021/art_4609031b73ad45e6a855df6fb3ea742d.html"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mofcom-gov-cn/get-regulation', {'url': 'https://www.mofcom.gov.cn/zfxxgk/zc/gz/art/2021/art_4609031b73ad45e6a855df6fb3ea742d.html'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mofcom-gov-cn/get-regulation", {
  "url": "https://www.mofcom.gov.cn/zfxxgk/zc/gz/art/2021/art_4609031b73ad45e6a855df6fb3ea742d.html"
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
	result, err := c.Run(ctx, "mofcom-gov-cn/get-regulation", sandbase.Params{
		"url": "https://www.mofcom.gov.cn/zfxxgk/zc/gz/art/2021/art_4609031b73ad45e6a855df6fb3ea742d.html",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mofcom-gov-cn/get-regulation` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Article URL on www.mofcom.gov.cn of the form https://www.mofcom.gov.cn/{column}/art/{year}/art_{32 hex}.html (http accepted). Legacy /article/*.shtml URLs are not served by the site and are rejected.  |

## Details

Retrieves the full text, metadata, and attachment links of an official regulation, notice, or policy document published on www.mofcom.gov.cn. It requires the direct URL of an article page matching the standard site path structure. The response extracts structured document details such as promulgation notes, publication dates, and paragraph-level body text organized by chapter headings.

### Use cases

- Extracting the complete text of a specific trade regulation found via search or listing endpoints.
- Downloading official Word or PDF attachments associated with MOFCOM administrative rules.
- Parsing regulatory articles and chapters into structured records for legal and compliance databases.
- Auditing historical revisions and promulgation notes of Chinese ministry-level economic rules.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mofcom-gov-cn/get-regulation" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.mofcom.gov.cn/zfxxgk/zc/gz/art/2021/art_4609031b73ad45e6a855df6fb3ea742d.html"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Article URL on www.mofcom.gov.cn of the form https://www.mofcom.gov.cn/{column}/art/{year}/art_{32 hex}.html (http accepted). Legacy /article/*.shtml URLs are not served by the site and are rejected. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "art_hash": "4609031b73ad45e6a855df6fb3ea742d",
  "column": "规章",
  "content_source": "中华人民共和国商务部",
  "country": "CN",
  "document_number": null,
  "downloads": [
    {
      "format": "docx",
      "label": "下载文字版",
      "url": "https://www.mofcom.gov.cn/api-gateway/jpaas-web-server/front/document/download?fileUrl=YW5UzzlvCwcM%2FNHHX%2FtT6Cfm6JZmR2kFHH6jTkxY0hLi%2FD5646jU7%2B6Ol9WyvX..."
    }
  ],
  "issue_date": null,
  "issuing_unit": null,
  "keywords": "拍卖",
  "language": "zh",
  "layout": "rules",
  "observed_at_ms": 1798476948709,
  "paragraph_count": 112,
  "promulgation_note": "(2004年12月2日商务部令第24号公布　根据2015年10月28日《商务部关于修改部分规章和规范性文件的决定》第一次修订　根据2019年11月30日《商务部关于废止和修改部分规章的决定》第二次修订)",
  "pub_date": "2025-05-27 10:24",
  "sections": [
    {
      "heading": "第一章 总则",
      "paragraphs": [
        "第一条　为规范拍卖行为，维护拍卖秩序，推动拍卖业的对外开放，促进拍卖业健康发展，根据《中华人民共和国拍卖法》（以下简称《拍卖法》）和有关外商投资的法律、行政法规和规章，制定本办法。"
      ]
    }
  ],
  "title": "拍卖管理办法",
  "url": "https://www.mofcom.gov.cn/zfxxgk/zc/gz/art/2021/art_4609031b73ad45e6a855df6fb3ea742d.html"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The official document title as published on the MOFCOM article page. |
| `column` | The publishing section or category name on the site, such as '规章'. |
| `pub_date` | Publication timestamp in 'YYYY-MM-DD HH:MM' format. |
| `promulgation_note` | Historical enactment and amendment notes, typically stating issuing order numbers and revision dates. |
| `layout` | Page template identifier detected during extraction, such as 'rules' or general article layouts. |
| `downloads[].format` | File extension of the downloadable document attachment, such as 'docx' or 'pdf'. |
| `downloads[].url` | Direct download URL for the document attachment hosted on the MOFCOM file server. |
| `sections[].heading` | Extracted chapter or section heading string. |
| `sections[].paragraphs[]` | List of plain-text paragraph strings contained within the section. |
| `paragraph_count` | Total integer count of body paragraphs parsed across all sections. |

### Notes

- The 'url' parameter must match the pattern 'https://www.mofcom.gov.cn/{column}/art/{year}/art_{32 hex}.html'; legacy '/article/*.shtml' paths are not supported.
- Article URLs can be sourced from sibling endpoints such as [mofcom-gov-cn/search-regulations](search-regulations.md), [mofcom-gov-cn/list-rules](list-rules.md), and [mofcom-gov-cn/list-policy-releases](list-policy-releases.md).
- Metadata fields like 'document_number', 'issuing_unit', and 'issue_date' will return null if the source page layout does not define that specific metadata block.
- Data comes from MOFCOM laws and regulations and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mofcom-gov-cn/get-regulation.json`](../../../catalog/models/mofcom-gov-cn/get-regulation.json) · Store page: https://www.sandbase.ai/model/mofcom-gov-cn/get-regulation
