# Meta Business Help Center Get Help Article API: pricing, parameters and code examples

`facebook/get-help-article` · data API · Meta Business Help Center · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/meta-business-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=facebook%2Fget-help-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Pull Meta Business Help Center articles in Markdown format with breadcrumbs, links, and sidebar topics using an article ID or page URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fget-help-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=facebook%2Fget-help-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "facebook/get-help-article", "id": "112167992830700"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('facebook/get-help-article', {'id': '112167992830700'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("facebook/get-help-article", {
  "id": "112167992830700"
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
	result, err := c.Run(ctx, "facebook/get-help-article", sandbase.Params{
		"id": "112167992830700",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/facebook/get-help-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string |  | Numeric article id, e.g. 112167992830700. Pattern: ^[0-9]{5,20}$.  |
| `url` | string |  | Pasted article URL, e.g. https://www.facebook.com/business/help/112167992830700. Pattern: ^https?://.  |
| `max_chars` | number |  | Cut content to this many characters. The whole article is returned when omitted.  |

## Details

This API retrieves a public Meta Business Help Center article as clean Markdown, including its title, breadcrumbs, body content, inline links, and related sidebar entries. It requires either a numeric article ID or a public Facebook Business Help URL.

### Use cases

- Read official guidance on ad delivery, learning phase criteria, and significant edit rules.
- Fetch technical setup steps for Meta Pixel, Conversions API, or Catalog sync issues.
- Verify Business Manager permissions, asset sharing rules, and ad account billing policies.
- Traverse related help topics and sidebar article collections for automated support workflows.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/facebook/get-help-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"id": "112167992830700"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `id` | string | No | Numeric article id, e.g. 112167992830700. Pattern: ^[0-9]{5,20}$. |
| `max_chars` | number | No | Cut content to this many characters. The whole article is returned when omitted. |
| `url` | string | No | Pasted article URL, e.g. https://www.facebook.com/business/help/112167992830700. Pattern: ^https?://. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "breadcrumb": [
    "Create ads from Ad Manager"
  ],
  "chars": 4372,
  "content": "The learning phase is the period when the delivery system still needs to learn about how an ad set may deliver and perform. During the learning phase, the de...",
  "description": "Learn what the learning phase is for ad sets in Meta Ads Manager, when ad sets exit the learning phase and how to avoid resetting it.",
  "id": "112167992830700",
  "links": [
    {
      "text": "results",
      "url": "https://www.facebook.com/business/help/611432918970668"
    }
  ],
  "observed_at_ms": 1798442056488,
  "related": [
    {
      "id": null,
      "title": "About managing ad volume",
      "url": "https://www.facebook.com/help/2720085414702598"
    }
  ],
  "section": "Create ads from Ad Manager",
  "section_articles": [
    {
      "id": "1000688343301256",
      "title": "About ad delivery",
      "topic": "Basics",
      "url": "https://www.facebook.com/business/help/1000688343301256"
    }
  ],
  "title": "About the learning phase for ad sets in Meta Ads Manager",
  "topic": "Learning Phase",
  "truncated": false,
  "url": "https://www.facebook.com/business/help/112167992830700"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | The unique numeric identifier of the help center article as a string. |
| `title` | The full main headline of the article. |
| `description` | The summary meta description of the article. |
| `content` | The full text content of the article formatted as Markdown. |
| `breadcrumb[]` | The hierarchical navigation path of section and topic names leading to the article. |
| `links[].url` | The destination URL for an inline hyperlink found within the article body. |
| `related[].id` | The numeric article identifier for a recommended related article, or null if not applicable. |
| `section_articles[].topic` | The subtopic grouping name for an article listed in the section sidebar. |
| `truncated` | Boolean flag indicating whether the article body was shortened by the max_chars parameter. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the article data was scraped. |

### Notes

- Accepts either a numeric `id` or a full `url`; query parameters and locale subdomains in URLs are ignored and the English article is fetched.
- Article IDs can be discovered using the [facebook/search-help](search-help.md) endpoint.
- Use `max_chars` to truncate the returned `content` field to a specific character count.
- Non-existent or invalid article IDs return a `not_found` response, and public Meta help pages do not provide a last-updated date.
- Data comes from Meta Business Help Center and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/facebook/get-help-article.json`](../../../catalog/models/facebook/get-help-article.json) · Store page: https://www.sandbase.ai/model/facebook/get-help-article
