# Financial Supervisory Service of Korea Get Post API: pricing, parameters and code examples

`fss-or-kr/get-post` · data API · Financial Supervisory Service of Korea · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/financial-supervisory-service-of-korea.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fss-or-kr%2Fget-post#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Extracting the full text and PDF/HWP attachments of a specific FSS press release or notice returned by list_press_releases or list_english_press_releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fss-or-kr%2Fget-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fss-or-kr%2Fget-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fss-or-kr/get-post", "url": "https://www.fss.or.kr/fss/bbs/B0000188/view.do?nttId=250680&menuNo=200218&pageIndex=1"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fss-or-kr/get-post', {'url': 'https://www.fss.or.kr/fss/bbs/B0000188/view.do?nttId=250680&menuNo=200218&pageIndex=1'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fss-or-kr/get-post", {
  "url": "https://www.fss.or.kr/fss/bbs/B0000188/view.do?nttId=250680&menuNo=200218&pageIndex=1"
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
	result, err := c.Run(ctx, "fss-or-kr/get-post", sandbase.Params{
		"url": "https://www.fss.or.kr/fss/bbs/B0000188/view.do?nttId=250680&menuNo=200218&pageIndex=1",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fss-or-kr/get-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | An FSS post URL on www.fss.or.kr or fss.or.kr (e.g. https://www.fss.or.kr/fss/bbs/B0000188/view.do?nttId=250555&menuNo=200218).  |

## Details

This API retrieves the full details of a specific board post from the Financial Supervisory Service of Korea (FSS) website. It accepts an FSS post URL and returns metadata such as title, department, contact information, publication date, view count, plain-text body, and attachment download links.

### Use cases

- Fetch official press releases and regulatory announcements from post URLs found via listing endpoints.
- Download attached policy documents in PDF, HWP, or HWPX formats for local archiving.
- Extract contact numbers and internal department assignments responsible for specific regulatory notices.
- Track engagement and dissemination of financial notices by monitoring page view counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fss-or-kr/get-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.fss.or.kr/fss/bbs/B0000188/view.do?nttId=250680&menuNo=200218&pageIndex=1"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | An FSS post URL on www.fss.or.kr or fss.or.kr (e.g. https://www.fss.or.kr/fss/bbs/B0000188/view.do?nttId=250555&menuNo=200218). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attachments": [
    {
      "name": "261228_(보도자료) 다가오는 양자시대, 질서 있는 양자내성암호(PQC) 전환을 통해 새로운 보안체계를 수립하겠습니다..hwpx (파일크기: 590KB)",
      "url": "https://www.fss.or.kr/fss/cmmn/file/fileDown.do?menuNo=200218&atchFileId=a1589a3359cc44f9a1f3c6bd6a10a39c&fileSn=1&bbsId="
    }
  ],
  "body": "",
  "contact": "3145-7130/8314",
  "department": "디지털금융총괄국/가상자산감독국",
  "published_date": "2026-12-28",
  "source_url": "https://www.fss.or.kr/fss/bbs/B0000188/view.do?nttId=250680&menuNo=200218&pageIndex=1",
  "team": "디지털리스크감독팀/가상자산시장감시팀",
  "title": "다가오는 양자시대, 질서 있는 양자내성암호(PQC) 전환을 통해 새로운 보안체계를 수립하겠습니다.",
  "views": 1696
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The title of the FSS notice or press release. |
| `published_date` | The publication date of the post formatted as YYYY-MM-DD. |
| `department` | The FSS department or division responsible for the notice. |
| `team` | The specific internal team or unit associated with the publication. |
| `contact` | Telephone contact numbers associated with the authoring departments. |
| `views` | The total number of page views recorded on the original post. |
| `body` | The plain-text body of the post, which may be empty if content is contained strictly within attachments. |
| `attachments[].name` | The original file name and reported file size of the downloadable attachment. |
| `attachments[].url` | The direct URL used to download the attached file. |
| `source_url` | The original URL of the FSS board post that was queried. |

### Notes

- The input `url` must point to an FSS post on www.fss.or.kr or fss.or.kr with valid query parameters like `nttId` and `menuNo`.
- Some posts distribute their entire content inside file attachments, resulting in an empty string for the `body` field.
- You can retrieve valid post URLs using [fss-or-kr/list-press-releases](list-press-releases.md) or [fss-or-kr/list-english-press-releases](list-english-press-releases.md).
- Data comes from Financial Supervisory Service of Korea and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fss-or-kr/get-post.json`](../../../catalog/models/fss-or-kr/get-post.json) · Store page: https://www.sandbase.ai/model/fss-or-kr/get-post
