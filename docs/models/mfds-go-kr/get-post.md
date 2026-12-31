# Ministry of Food and Drug Safety Post Details API: pricing, parameters and code examples

`mfds-go-kr/get-post` · data API · Ministry of Food and Drug Safety · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ministry-of-food-and-drug-safety.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mfds-go-kr%2Fget-post#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading the full content and downloadable documents of a specific MFDS post.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mfds-go-kr%2Fget-post#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mfds-go-kr%2Fget-post#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mfds-go-kr/get-post", "url": "https://www.mfds.go.kr/brd/m_211/view.do?seq=15002"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mfds-go-kr/get-post', {'url': 'https://www.mfds.go.kr/brd/m_211/view.do?seq=15002'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mfds-go-kr/get-post", {
  "url": "https://www.mfds.go.kr/brd/m_211/view.do?seq=15002"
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
	result, err := c.Run(ctx, "mfds-go-kr/get-post", sandbase.Params{
		"url": "https://www.mfds.go.kr/brd/m_211/view.do?seq=15002",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mfds-go-kr/get-post` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full MFDS view.do URL (e.g. 'https://www.mfds.go.kr/brd/m_99/view.do?seq=50615').  |

## Details

This API retrieves the complete content of an individual Ministry of Food and Drug Safety (MFDS) board post, such as a notice, safety standard, or press release. It requires the target post's full web URL and returns the title, publication date, view count, body text, and file attachment links.

### Use cases

- Extracting the full text of food and livestock safety standards for regulatory compliance archives.
- Downloading official guideline attachments and supplementary documents from specific MFDS notices.
- Ingesting individual MFDS press releases into regulatory monitoring systems.
- Tracking public attention on specific announcements by monitoring the recorded view counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mfds-go-kr/get-post" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.mfds.go.kr/brd/m_211/view.do?seq=15002"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full MFDS view.do URL (e.g. 'https://www.mfds.go.kr/brd/m_99/view.do?seq=50615'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attachments": [],
  "content": "「식품 및 축산물 안전관리인증기준」 고시 전문(제2026-101호, 2026.12.24.) 입니다.",
  "published_date": "2026-12-24",
  "source_url": "https://www.mfds.go.kr/brd/m_211/view.do?seq=15002",
  "title": "「식품 및 축산물 안전관리인증기준」 고시전문(제2026-101호, 2026.12.24.)",
  "views": 1248
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | The headline or title of the post as published on the MFDS portal. |
| `content` | The complete text body of the announcement or notice. |
| `published_date` | The date the post was published, formatted as YYYY-MM-DD. |
| `views` | The cumulative number of page views the post has received. |
| `source_url` | The full original URL of the MFDS post requested. |
| `attachments` | A list of downloadable files or attachments associated with the post. |

### Notes

- The input `url` must be a valid MFDS view URL containing the post sequence identifier parameter (`seq`).
- If a post does not have any downloadable files, `attachments` returns an empty array.
- Target post URLs can be discovered by querying [mfds-go-kr/list-board](list-board.md).
- Data comes from Ministry of Food and Drug Safety and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mfds-go-kr/get-post.json`](../../../catalog/models/mfds-go-kr/get-post.json) · Store page: https://www.sandbase.ai/model/mfds-go-kr/get-post
