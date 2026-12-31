# Fandom Wikis Page Content API: pricing, parameters and code examples

`fandom/get-page` · data API · Fandom Wikis · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fandom-wikis.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fandom%2Fget-page#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Read a specific Fandom wiki article by (wiki, page) or by pasting a https://<wiki>.fandom.com/wiki/<title> URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fandom%2Fget-page#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fandom%2Fget-page#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fandom/get-page", "page": "Tatooine"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fandom/get-page', {'page': 'Tatooine'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fandom/get-page", {
  "page": "Tatooine"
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
	result, err := c.Run(ctx, "fandom/get-page", sandbase.Params{
		"page": "Tatooine",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fandom/get-page` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | string | yes | Page title (e.g. Blue_milk) or full https://<wiki>.fandom.com/wiki/<title> URL.  |
| `wiki` | string |  | Fandom wiki subdomain (optional if page is a full https://<wiki>.fandom.com/wiki/... URL).  |

## Details

The Fandom Wikis Get Page API returns the plain-text body, category tags, section structure, and metadata for a specific Fandom wiki article. It requires either a page title paired with a wiki subdomain, or a full Fandom article URL.

### Use cases

- Ingesting unstructured wiki article text and outlines into search indexes or LLM pipelines.
- Reading category classifications to tag and organize wiki topics automatically.
- Generating an interactive table of contents using the parsed section titles, levels, and anchor links.
- Auditing page metadata such as revision IDs and canonical URLs for wiki management.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fandom/get-page" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"page": "Tatooine", "wiki": "starwars"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | string | Yes | Page title (e.g. Blue_milk) or full https://<wiki>.fandom.com/wiki/<title> URL. |
| `wiki` | string | No | Fandom wiki subdomain (optional if page is a full https://<wiki>.fandom.com/wiki/... URL). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body_text": "   \nI have a bad feeling about this&#8230;\nThis article has multiple issues and is in need of major additions and/or work. \nThis article would benefit from t...",
  "categories": [
    "Canon articles"
  ],
  "display_title": "Tatooine",
  "page_id": 452688,
  "rev_id": 15901069,
  "sections": [
    {
      "anchor": "Description",
      "heading": "Description",
      "index": "1",
      "level": 1,
      "number": "1"
    }
  ],
  "source_url": "https://starwars.fandom.com/api.php?action=parse&page=Tatooine&prop=text%7Ccategories%7Csections%7Cdisplaytitle%7Crevid&disableeditsection=1&format=json&form...",
  "title": "Tatooine",
  "url": "https://starwars.fandom.com/wiki/Tatooine",
  "wiki": "starwars"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `body_text` | Plain-text content extracted from the wiki article body. |
| `categories[]` | Name of a category assigned to the wiki article. |
| `display_title` | Rendered title of the page as presented in the wiki's header. |
| `page_id` | Unique integer identifier for the page within the specific wiki database. |
| `rev_id` | Unique integer identifier for the latest parsed revision of the article. |
| `sections[].anchor` | URL anchor slug used to navigate directly to the section on the live page. |
| `sections[].heading` | Text label of the section header. |
| `sections[].level` | Nesting depth of the section heading, represented as an integer. |
| `url` | Canonical web URL of the page on Fandom. |
| `wiki` | Subdomain identifying the source Fandom community. |

### Notes

- The `wiki` parameter is optional if a complete URL starting with `https://<wiki>.fandom.com/wiki/` is passed into the `page` parameter.
- To find page titles to fetch with this endpoint, query [fandom/search-pages](search-pages.md) or list members with [fandom/list-category-members](list-category-members.md).
- The `body_text` field contains plain text stripped of HTML tags, but may include article maintenance warnings and raw character entities.
- Data comes from Fandom Wikis and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fandom/get-page.json`](../../../catalog/models/fandom/get-page.json) · Store page: https://www.sandbase.ai/model/fandom/get-page
