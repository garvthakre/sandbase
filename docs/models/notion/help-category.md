# Notion Docs, Help Center, Help Category API: pricing, parameters and code examples

`notion/help-category` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Fhelp-category#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To list the help articles on one topic area with their titles (for example `security-and-privacy`, `plans-billing-and-payment`, `notion-ai`), then read them with help_article.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fhelp-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fhelp-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/help-category", "category": "new-to-notion"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/help-category', {'category': 'new-to-notion'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/help-category", {
  "category": "new-to-notion"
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
	result, err := c.Run(ctx, "notion/help-category", sandbase.Params{
		"category": "new-to-notion",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/help-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.notion.com/help/category/ URL in any locale, as an alternative to `category`.  |
| `locale` | string |  | Help center locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and…  |
| `category` | string |  | Category slug, e.g. `security-and-privacy`.  |

## Details

This API returns all articles and guides contained within a specified Notion help center category, including localized titles, slugs, kinds, and URLs. It requires either a category slug or a full category URL, and accepts an optional locale parameter to retrieve translated content.

### Use cases

- List all article slugs under a specific topic area to systematically retrieve content with the help article API.
- Map help category structures and URLs into internal customer support knowledge bases.
- Audit published documentation counts and titles across different product feature areas.
- Retrieve localized titles and links for help content in non-English locales like French or Japanese.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/help-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"category": "new-to-notion"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category slug, e.g. `security-and-privacy`. |
| `locale` | string | No | Help center locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and `en-au` map to their site locale. A localized URL selects its locale too. |
| `url` | string | No | A www.notion.com/help/category/ URL in any locale, as an alternative to `category`. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "articles": [
    {
      "kind": "article",
      "slug": "intro-to-workspaces",
      "title": "Intro to workspaces",
      "url": "https://www.notion.com/help/intro-to-workspaces"
    }
  ],
  "category": {
    "name": "Notion basics",
    "slug": "new-to-notion",
    "url": "https://www.notion.com/help/category/new-to-notion"
  },
  "count": 24,
  "locale": "en",
  "observed_at_ms": 1798477954006,
  "source_url": "https://www.notion.com/help/category/new-to-notion/all"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `articles[]` | List of articles and guides categorized under the requested category. |
| `articles[].kind` | Type of document, such as "article". |
| `articles[].slug` | URL slug identifying the individual help article. |
| `articles[].title` | Title of the article in the specified locale. |
| `articles[].url` | Canonical web URL pointing to the help article. |
| `category.name` | Display name of the category in the specified locale. |
| `category.slug` | URL slug identifying the category. |
| `count` | Total number of articles returned for the category. |
| `locale` | Language code applied to the request, defaulting to "en". |
| `observed_at_ms` | Unix timestamp in milliseconds representing when the data was captured. |

### Notes

- Input can be provided either as a category slug via `category` or as a full Notion help center URL via `url`.
- Category slugs can be discovered using [notion/list-help-categories](list-help-categories.md), and individual article content can be fetched using [notion/help-article](help-article.md).
- Invalid or unrecognized categories return a `not_found` error.
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/help-category.json`](../../../catalog/models/notion/help-category.json) · Store page: https://www.sandbase.ai/model/notion/help-category
