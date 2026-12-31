# Ministry of Food and Drug Safety Board Notices API: pricing, parameters and code examples

`mfds-go-kr/list-board` · data API · Ministry of Food and Drug Safety · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ministry-of-food-and-drug-safety.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mfds-go-kr%2Flist-board#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Browsing or searching South Korean food and drug safety standards, recalls, notices, or press releases.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mfds-go-kr%2Flist-board#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mfds-go-kr%2Flist-board#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mfds-go-kr/list-board"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mfds-go-kr/list-board', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mfds-go-kr/list-board", {});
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
	result, err := c.Run(ctx, "mfds-go-kr/list-board", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mfds-go-kr/list-board` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page number (default 1).  |
| `board` | string |  | Target MFDS board (default 'standards').  |
| `query` | string |  | Optional keyword search query.  |
| `continuation` | string |  | Opaque page cursor from a previous call.  |

## Details

This API lists and searches regulatory posts from South Korea's Ministry of Food and Drug Safety (MFDS) across four core boards: safety standards, press releases, public notices, and English press releases. It accepts parameters for board selection, page indexing or continuation cursors, and optional keyword search queries.

### Use cases

- Tracking new and updated South Korean food and livestock safety standards.
- Searching public regulatory notices for specific compliance keywords or decree numbers.
- Monitoring official English and Korean press releases regarding product recalls and advisories.
- Collecting publication identifiers and URLs to fetch full post contents using downstream endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mfds-go-kr/list-board" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `board` | string | No | Target MFDS board (default 'standards'). |
| `continuation` | string | No | Opaque page cursor from a previous call. |
| `page` | number | No | 1-based page number (default 1). |
| `query` | string | No | Optional keyword search query. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "board": "standards",
  "continuation": "2",
  "items": [
    {
      "department": null,
      "number": "1172",
      "seq": "15002",
      "title": "「식품 및 축산물 안전관리인증기준」 고시전문(제2026-101호, 2026.12.24.)",
      "url": "https://www.mfds.go.kr/brd/m_211/view.do?seq=15002",
      "views": 1245
    }
  ],
  "page": 1,
  "query": null,
  "source_url": "https://www.mfds.go.kr/brd/m_211/list.do?page=1",
  "total_count": 10
}
```

### Response fields

| Field | Meaning |
|---|---|
| `board` | Identifier of the queried MFDS regulatory board (for example, 'standards'). |
| `continuation` | Cursor string passed to the continuation parameter to retrieve the next page of results. |
| `items[].number` | Display sequence or index number of the post on the board as a string. |
| `items[].seq` | Unique post sequence identifier used in MFDS post URLs. |
| `items[].title` | Headline or official title of the regulatory post. |
| `items[].url` | Direct URL to view the post on the official MFDS website. |
| `items[].views` | Total count of views recorded for the post on the MFDS portal. |
| `page` | Current 1-based page number of the response. |
| `source_url` | Full URL of the source MFDS board page corresponding to the request. |
| `total_count` | Number of items returned in the current response page. |

### Notes

- Supported board identifiers include 'standards' (m_211), 'press_releases' (m_99), 'notices' (m_74), and 'english_press' (m_61), defaulting to 'standards'.
- Pagination can be controlled either using the 1-based `page` number parameter or by passing the returned `continuation` cursor token.
- Use the extracted post sequence ID or URL with [mfds-go-kr/get-post](get-post.md) to retrieve complete post body content and attachments.
- Data comes from Ministry of Food and Drug Safety and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mfds-go-kr/list-board.json`](../../../catalog/models/mfds-go-kr/list-board.json) · Store page: https://www.sandbase.ai/model/mfds-go-kr/list-board
