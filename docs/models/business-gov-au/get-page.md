# Australian Government Business Portal Get Page API: pricing, parameters and code examples

`business-gov-au/get-page` · data API · Australian Government Business Portal · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/australian-government-business-portal.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=business-gov-au%2Fget-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Reading full content of an Australian business guide, registration rule page, or news article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=business-gov-au%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=business-gov-au%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "business-gov-au/get-page", "url": "https://business.gov.au/grants-and-programs/10000-gigs-the-victorian-gig-fund"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('business-gov-au/get-page', {'url': 'https://business.gov.au/grants-and-programs/10000-gigs-the-victorian-gig-fund'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("business-gov-au/get-page", {
  "url": "https://business.gov.au/grants-and-programs/10000-gigs-the-victorian-gig-fund"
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
	result, err := c.Run(ctx, "business-gov-au/get-page", sandbase.Params{
		"url": "https://business.gov.au/grants-and-programs/10000-gigs-the-victorian-gig-fund",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/business-gov-au/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string | yes | Full https://business.gov.au/... URL or relative path starting with /.  |

## Details

This API extracts the text content and metadata from any guide, article, or program page on business.gov.au. It requires a single page URL or relative path as input and returns the extracted title, summary description, full body text, and paragraph count.

### Use cases

- Ingesting full text from Australian business guides into a compliance knowledge base.
- Fetching the full article body for URLs discovered via [business-gov-au/list-news](list-news.md).
- Tracking textual updates to business registration and licensing guidance pages.
- Extracting plain-text summaries and details from government program announcements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/business-gov-au/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url": "https://business.gov.au/grants-and-programs/10000-gigs-the-victorian-gig-fund"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url` | string | Yes | Full https://business.gov.au/... URL or relative path starting with /. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Grants of up to $5,500 to present 10 gigs or up to $11,000 to present 20 gigs.\n\nLicensed music venues state-wide and local venues (outer-metro and regional V...",
  "description": "Find out how to get funding for a live music venue.",
  "paragraph_count": 6,
  "source_url": "https://business.gov.au/grants-and-programs/10000-gigs-the-victorian-gig-fund",
  "title": "Funding for Victorian live music venues"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body_text` | The main text content extracted from the page, formatted as plain text with newline-separated paragraphs. |
| `description` | The summary or meta description text specified for the page. |
| `paragraph_count` | The integer count of paragraphs parsed in the body content. |
| `source_url` | The full URL of the requested business.gov.au page. |
| `title` | The main headline or document title of the page. |

### Notes

- The input `url` accepts either an absolute URL starting with `https://business.gov.au/` or a relative path starting with `/`.
- HTML tags are stripped from the response, returning clean plain text in `body_text`.
- To find article URLs to pass to this endpoint, use [business-gov-au/list-news](list-news.md).
- Data comes from Australian Government Business Portal and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/business-gov-au/get-page.json`](../../../catalog/models/business-gov-au/get-page.json) · Store page: https://www.sandbase.ai/model/business-gov-au/get-page
