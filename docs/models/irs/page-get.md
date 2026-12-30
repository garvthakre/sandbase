# IRS Page Get API: pricing, parameters and code examples

`irs/page-get` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Fpage-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Get structured content, revision timestamps, language variants, and links from any irs.gov webpage by providing a full IRS URL or relative site path.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fpage-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fpage-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/page-get", "url": "/"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/page-get', {'url': '/'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/page-get", {
  "url": "/"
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
	result, err := c.Run(ctx, "irs/page-get", sandbase.Params{
		"url": "/",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/page-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full https://www.irs.gov/... URL (any language prefix) or a site path starting with `/`. Files under /pub/ are rejected.  |

## Details

This API returns the structured content and metadata of an individual web page from www.irs.gov. It requires a full IRS URL or relative site path as input. The response provides page titles, revision timestamps, language variants, outbound links, and body text segmented by heading.

### Use cases

- Verify the current eligibility rules and phase-out dates for specific tax credits.
- Check the latest review and modification dates for IRS forms and instructions.
- Extract lists of referenced guide documents and downloadable PDF links from article pages.
- Fetch corresponding non-English URLs for pages available in alternate languages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/page-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "/"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full https://www.irs.gov/... URL (any language prefix) or a site path starting with `/`. Files under /pub/ are rejected. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "canonical_url": "https://www.irs.gov/",
  "date_posted": null,
  "description": "Pay your taxes. Get your refund status. Find IRS forms and answers to tax questions. We help you understand and meet your federal tax responsibilities.",
  "lang": "en",
  "language_variants": [
    {
      "lang": "en",
      "url": "https://www.irs.gov/"
    }
  ],
  "last_modified": "2026-12-16T22:21:05Z",
  "last_reviewed": null,
  "links": [
    {
      "is_pdf": false,
      "text": "Create account",
      "url": "https://www.irs.gov/your-account"
    }
  ],
  "node_id": 58476,
  "path": "/",
  "requested_url": "https://www.irs.gov/",
  "retrieved_at": "2026-12-28T06:58:05Z",
  "sections": [
    {
      "anchor": null,
      "heading": "Do more with an IRS account",
      "level": 2,
      "text": "Access your tax information with an Individual, Business or Tax Pro Account\nRefund status\nTax records\nPayments\nNotifications\nCreate account\nIRS App\nIRS App"
    }
  ],
  "title": "Internal Revenue Service",
  "url": "https://www.irs.gov/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `canonical_url` | The standard canonical URL designated for the IRS page. |
| `last_modified` | An ISO 8601 timestamp recording when the page was last modified on the server. |
| `node_id` | The internal Drupal content management system node identifier as an integer. |
| `sections[]` | A list of content blocks on the page, partitioned by headings. |
| `sections[].heading` | The text of the heading that starts the section. |
| `sections[].level` | The heading level represented as an integer (for example, 2 for an H2 element). |
| `sections[].text` | Plain text content under the heading, with list entries and table rows rendered one per line. |
| `links[].is_pdf` | A boolean flag indicating whether the target URL points directly to a PDF file. |
| `language_variants[].lang` | The language code for an alternate localized version of the page, such as 'es' or 'zh-hans'. |

### Notes

- The url parameter accepts either a relative path starting with `/` or a full `https://www.irs.gov/` URL; file paths under `/pub/` are rejected.
- Text is returned as plain text without interpretation or styling, separating list elements and table rows with newline characters.
- You can find page paths and form URLs across www.irs.gov using [irs/site-search](site-search.md) or [irs/forms-search](forms-search.md).
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/page-get.json`](../../../catalog/models/irs/page-get.json) · Store page: https://www.sandbase.ai/model/irs/page-get
