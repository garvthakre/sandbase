# Priority Pass lounge directory, Get Article API: pricing, parameters and code examples

`prioritypass/get-article` · data API · Priority Pass lounge directory, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/priority-pass-lounge-directory.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=prioritypass%2Fget-article#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Read a press release or blog post found through list_articles.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Fget-article#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=prioritypass%2Fget-article#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "prioritypass/get-article", "kind": "newsroom", "slug": "priority-pass-excellence-awards-2026-pioneer-all-star-winners"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('prioritypass/get-article', {'kind': 'newsroom', 'slug': 'priority-pass-excellence-awards-2026-pioneer-all-star-winners'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("prioritypass/get-article", {
  "kind": "newsroom",
  "slug": "priority-pass-excellence-awards-2026-pioneer-all-star-winners"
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
	result, err := c.Run(ctx, "prioritypass/get-article", sandbase.Params{
		"kind": "newsroom",
		"slug": "priority-pass-excellence-awards-2026-pioneer-all-star-winners",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/prioritypass/get-article` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `kind` | string | yes | Kind.  |
| `slug` | string | yes | Article slug from list_articles, e.g. priority-pass-private-launches. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$.  |
| `locale` | string |  | Site locale prefix; default en-GB.  |

## Details

This API returns the full content and metadata for a single Priority Pass newsroom or blog article. It requires an article slug and content kind, with an optional locale parameter to retrieve localized text. The response includes flattened plain-text body sections, publication dates, images, and external URLs.

### Use cases

- Displaying the full text of press releases and announcements within a travel dashboard.
- Ingesting partner and award updates into an internal media-monitoring pipeline.
- Extracting clean plain-text sections for automated summarization or search indexing.
- Presenting official company blog posts alongside lounge and airport guides.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/prioritypass/get-article" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"kind": "newsroom", "slug": "priority-pass-excellence-awards-2026-pioneer-all-star-winners"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `kind` | string | Yes | Kind. |
| `locale` | string | No | Site locale prefix; default en-GB. |
| `slug` | string | Yes | Article slug from list_articles, e.g. priority-pass-private-launches. Pattern: ^[a-z0-9]+(-[a-z0-9]+)*$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "Priority Pass Celebrates the People and Pioneers Shaping the Future of Airport Experiences\n\n- 2026 Priority Pass Excellence Awards recognise three All Star o...",
  "description": "Priority Pass, the original and market-leading airport lounge and experiences programme, has announced the winners of the Pioneer of the Year and All Star of...",
  "id": "1uPp25h1GvZvjtkW3PAFPA",
  "image_url": "https://images.ctfassets.net/8xe045a85o8w/2AnJl3hXZ0qwLvRjt8xmjJ/b91ce8e09d084a69d838e08f92fbac83/PP_LoungeShoot_2024-.jpg",
  "kind": "newsroom",
  "locale": "en-GB",
  "observed_at_ms": 1798476524076,
  "published_date": "2026-09-30T00:00+01:00",
  "sections": [
    {
      "text": "Priority Pass Celebrates the People and Pioneers Shaping the Future of Airport Experiences\n\n- 2026 Priority Pass Excellence Awards recognise three All Star o...",
      "title": "Shaping the Future of Airport Experiences"
    }
  ],
  "slug": "priority-pass-excellence-awards-2026-pioneer-all-star-winners",
  "title": "People and Innovation in Airport Experiences ",
  "type": "News",
  "url": "https://www.prioritypass.com/en-GB/newsroom/priority-pass-excellence-awards-2026-pioneer-all-star-winners"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `id` | Unique string identifier assigned to the article. |
| `title` | Main headline or title of the article. |
| `slug` | URL-friendly article identifier matching the requested slug. |
| `published_date` | Article publication timestamp formatted as an ISO 8601 string with timezone offset. |
| `image_url` | Direct HTTPS URL to the article's featured image asset. |
| `body_text` | Full plain-text content of the article with all sections joined together. |
| `sections[]` | List of individual content sections dividing the article. |
| `sections[].title` | Subheading or title of the content section. |
| `sections[].text` | Plain text of the section with formatting flattened and links written as text (url). |
| `url` | Canonical web URL pointing to the published article on the Priority Pass website. |

### Notes

- Article slugs can be retrieved in advance using [prioritypass/list-articles](list-articles.md).
- The slug parameter expects lowercase alphanumeric characters separated by hyphens (pattern `^[a-z0-9]+(-[a-z0-9]+)*$`).
- The locale parameter defaults to `en-GB` if not specified in the request.
- Rich-text elements in the source article, such as lists and hyperlinks, are flattened to plain text with links rendered inline as `text (url)`.
- Data comes from Priority Pass lounge directory, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/prioritypass/get-article.json`](../../../catalog/models/prioritypass/get-article.json) · Store page: https://www.sandbase.ai/model/prioritypass/get-article
