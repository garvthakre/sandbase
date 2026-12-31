# UK Financial Conduct Authority Page Details API: pricing, parameters and code examples

`fca-org-uk/get-page` · data API · UK Financial Conduct Authority · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/uk-financial-conduct-authority.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fca-org-uk%2Fget-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Extracting the full text, dates, categories, and PDF attachment links from an fca.org.uk news, publication, or warning page.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fca-org-uk%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fca-org-uk%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fca-org-uk/get-page", "url": "https://www.fca.org.uk/news/press-releases/fca-opens-investigation-own-gold-global-limited"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fca-org-uk/get-page', {'url': 'https://www.fca.org.uk/news/press-releases/fca-opens-investigation-own-gold-global-limited'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fca-org-uk/get-page", {
  "url": "https://www.fca.org.uk/news/press-releases/fca-opens-investigation-own-gold-global-limited"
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
	result, err := c.Run(ctx, "fca-org-uk/get-page", sandbase.Params{
		"url": "https://www.fca.org.uk/news/press-releases/fca-opens-investigation-own-gold-global-limited",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fca-org-uk/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full fca.org.uk URL (e.g. 'https://www.fca.org.uk/news/press-releases/fca-fines-equifax-failures-protect-consumer-credit-data') or path ('/news/...').  |

## Details

This API extracts structured content and metadata from a specific UK Financial Conduct Authority (FCA) webpage. It requires either a full fca.org.uk URL or a relative site path and returns the title, publication dates, body text, topics, and attached PDF links.

### Use cases

- Extracting full text and dates from FCA enforcement press releases for compliance records.
- Tracking consumer warning notices regarding unauthorized investment firms.
- Collecting download links for policy statement and consultation PDFs.
- Ingesting regulatory announcements into internal risk and legal monitoring feeds.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fca-org-uk/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.fca.org.uk/news/press-releases/fca-opens-investigation-own-gold-global-limited"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full fca.org.uk URL (e.g. 'https://www.fca.org.uk/news/press-releases/fca-fines-equifax-failures-protect-consumer-credit-data') or path ('/news/...'). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "The FCA is investigating Own Gold Global Limited, which has been offering loan note investments.\n\nA loan note or mini-bond usually involves lending money to ...",
  "description": "The FCA is investigating Own Gold Global Limited, which has been offering loan note investments.",
  "keywords": [],
  "pdf_links": [],
  "published_at": "23/12/2026",
  "section": "News",
  "title": "FCA opens investigation into Own Gold Global Limited",
  "topics": [
    "Press Releases"
  ],
  "updated_at": "23/12/2026",
  "url": "https://www.fca.org.uk/news/press-releases/fca-opens-investigation-own-gold-global-limited"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `title` | Headline or title of the FCA article, warning, or publication. |
| `body_text` | Full plain text content extracted from the main body of the webpage. |
| `description` | Short summary or meta description of the page. |
| `section` | Top-level FCA website section where the page is hosted, such as 'News'. |
| `topics[]` | Subject and category tags assigned to the page by the FCA. |
| `published_at` | Initial publication date formatted as DD/MM/YYYY. |
| `updated_at` | Date of the most recent page update formatted as DD/MM/YYYY. |
| `url` | Full canonical URL of the retrieved FCA webpage. |

### Notes

- The `url` parameter accepts both full URLs (e.g., starting with https://www.fca.org.uk) and relative paths (e.g., /news/...).
- Dates are represented as strings in DD/MM/YYYY format.
- Array fields such as `pdf_links` and `keywords` return empty arrays when the source page contains no attachments or keywords.
- You can discover article paths and URLs to use with this endpoint via [fca-org-uk/list-feed](list-feed.md).
- Data comes from UK Financial Conduct Authority and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fca-org-uk/get-page.json`](../../../catalog/models/fca-org-uk/get-page.json) · Store page: https://www.sandbase.ai/model/fca-org-uk/get-page
