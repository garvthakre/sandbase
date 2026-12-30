# Notion Docs, Help Center, List Help Categories API: pricing, parameters and code examples

`notion/list-help-categories` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Flist-help-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To browse the help center by area, or to find the category slug for help_category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-help-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-help-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/list-help-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/list-help-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/list-help-categories", {});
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
	result, err := c.Run(ctx, "notion/list-help-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/list-help-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `locale` | string |  | Help center locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and…  |

## Details

This API returns the section and category tree from the Notion Help Center sidebar. It accepts an optional locale parameter to retrieve localized category names, slugs, and URLs. When omitted, the response defaults to English.

### Use cases

- Construct a customized navigation sidebar that matches the official Notion Help Center structure.
- Lookup category slugs to pass into [notion/help-category](help-category.md) for article retrieval.
- Map out available help topics for an automated customer support chatbot.
- Audit documentation coverage and localized topic names across multiple languages.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/list-help-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Help center locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and `en-au` map to their site locale. A localized URL selects its locale too. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_count": 27,
  "locale": "en",
  "observed_at_ms": 1798475120727,
  "sections": [
    {
      "categories": [
        {
          "name": "Notion basics",
          "slug": "new-to-notion",
          "url": "https://www.notion.com/help/category/new-to-notion"
        }
      ],
      "name": "Get started",
      "slug": "get-started",
      "url": "https://www.notion.com/help/get-started"
    }
  ],
  "source_url": "https://www.notion.com/help"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_count` | Total count of help categories across all sections. |
| `locale` | Language or region code applied to the response, such as 'en'. |
| `observed_at_ms` | Unix timestamp in milliseconds indicating when the category tree was recorded. |
| `sections[].name` | Localized display name of the top-level help section. |
| `sections[].slug` | URL slug representing the top-level section. |
| `sections[].url` | Canonical URL for the section overview page. |
| `sections[].categories[].name` | Localized name of the sub-category. |
| `sections[].categories[].slug` | Unique slug for the category, used to query category-specific endpoints. |
| `sections[].categories[].url` | Canonical URL for the category listing page. |
| `source_url` | Full URL of the Notion Help Center homepage evaluated for this locale. |

### Notes

- Accepts standard locale codes like `en`, `de`, `ja`, and `zh-cn`, with aliases like `pt-br` or `zh` mapping to their corresponding site locales automatically.
- Category slugs found in `sections[].categories[].slug` can be passed to [notion/help-category](help-category.md) to fetch the articles belonging to that category.
- The entire category structure is returned in a single response without pagination.
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/list-help-categories.json`](../../../catalog/models/notion/list-help-categories.json) · Store page: https://www.sandbase.ai/model/notion/list-help-categories
