# Railway Site Page Content API: pricing, parameters and code examples

`railway/get-site-page` · data API · Railway · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/railway.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=railway%2Fget-site-page#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read a railway.com company, product or legal page such as the careers page (values, perks, how to apply) or the acceptable use policy summary.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-site-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=railway%2Fget-site-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "railway/get-site-page", "path": "legal/terms"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('railway/get-site-page', {'path': 'legal/terms'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("railway/get-site-page", {
  "path": "legal/terms"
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
	result, err := c.Run(ctx, "railway/get-site-page", sandbase.Params{
		"path": "legal/terms",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/railway/get-site-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a railway.com URL, e.g. https://railway.com/legal/privacy. Pattern: ^https?://.  |
| `path` | string |  | Page path such as `legal/terms`, `careers` or `free-vm`; `.md` is accepted.  |
| `max_chars` | number |  | Cut `content` to this many characters. The whole document is returned when omitted.  |

## Details

Fetches the Markdown content and heading outline of a railway.com company, product, or legal page. It requires either a page path such as `legal/terms` or a complete railway.com URL, with an optional character limit. Note that legal pages returned as Markdown are navigational summaries rather than binding legal text.

### Use cases

- Read the company careers page to extract perks, values, and application steps.
- Fetch summaries of compliance and legal documents such as the terms of service or acceptable use policy.
- Extract structured heading outlines from product feature pages for site mapping or indexing.
- Pull informational content from product pages like `free-vm` or `sandboxes` into internal knowledge bases.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/railway/get-site-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"path": "legal/terms"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `max_chars` | number | No | Cut `content` to this many characters. The whole document is returned when omitted. |
| `path` | string | No | Page path such as `legal/terms`, `careers` or `free-vm`; `.md` is accepted. |
| `url` | string | No | Alternatively a railway.com URL, e.g. https://railway.com/legal/privacy. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "chars": 2299,
  "content": "# Railway Terms of Service\n\nThis page is a navigational summary of Railway's Terms of Service. **The authoritative, binding version is the HTML page at https...",
  "description": null,
  "markdown_url": "https://railway.com/legal/terms.md",
  "observed_at_ms": 1798478074458,
  "outline": [
    {
      "level": 2,
      "text": "What the Terms cover"
    }
  ],
  "path": "legal/terms",
  "title": "Terms of Service",
  "truncated": false,
  "url": "https://railway.com/legal/terms"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content` | The page body formatted as Markdown. |
| `chars` | Total character count of the returned Markdown content. |
| `title` | The title of the page as a string. |
| `path` | The relative path of the requested page, such as `legal/terms`. |
| `url` | The full canonical HTTP URL of the HTML version of the page. |
| `markdown_url` | The direct URL pointing to the raw `.md` source file. |
| `outline[]` | An array representing the heading hierarchy of the document. |
| `outline[].level` | The heading level as an integer, corresponding to Markdown heading depth (such as 2 for `##`). |
| `outline[].text` | The plain text content of the heading. |
| `truncated` | Boolean indicating if the `content` field was shortened by the `max_chars` parameter. |

### Notes

- Paths restricted by railway.com's robots.txt (such as `dashboard`, `project`, or `account`) are refused, and unlisted routes return a `not_found` error.
- Pass `max_chars` to cut the `content` string to a specific length; when omitted, the full document is returned.
- For pricing details, use [railway/get-pricing](get-pricing.md) instead of querying the pricing page directly.
- Technical documentation and guides should be fetched using [railway/get-doc-page](get-doc-page.md).
- Data comes from Railway and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/railway/get-site-page.json`](../../../catalog/models/railway/get-site-page.json) · Store page: https://www.sandbase.ai/model/railway/get-site-page
