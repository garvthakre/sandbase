# Notion Docs, Help Center, List Templates API: pricing, parameters and code examples

`notion/list-templates` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Flist-templates#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To browse Notion templates for a use case (`projects`, `work`, `school`, `personal`, `ai-skills`, subcategory slugs) or to watch a category for new and updated templates.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-templates#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Flist-templates#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/list-templates"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/list-templates', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/list-templates", {});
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
	result, err := c.Run(ctx, "notion/list-templates", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/list-templates` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page of a category. Defaults to 1.  |
| `locale` | string |  | Help center locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and…  |
| `category` | string |  | Category or subcategory slug, e.g. `projects` or `roadmaps-calendars`.  |

## Details

This API retrieves templates and categories from the Notion template gallery. When called with a category slug, it returns paginated templates sorted by popularity along with subcategory metadata. When called without parameters, it returns the gallery homepage's featured categories and top templates.

### Use cases

- Browse templates for specific use cases like project management, personal finance, or education.
- Monitor a specific category slug for newly added or updated community templates.
- Collect template metadata and public preview site URLs across various localized gallery pages.
- Map category structures and template counts across different gallery sections.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/list-templates" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category or subcategory slug, e.g. `projects` or `roadmaps-calendars`. |
| `locale` | string | No | Help center locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and `en-au` map to their site locale. A localized URL selects its locale too. |
| `page` | number | No | 1-based page of a category. Defaults to 1. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "name": "New Years",
      "slug": "new-years",
      "template_count": 606,
      "url": "https://www.notion.com/templates/category/new-years"
    }
  ],
  "category": null,
  "count": 6,
  "next_page": null,
  "observed_at_ms": 1798475124230,
  "query": {
    "category": null,
    "locale": "en",
    "page": 1
  },
  "source_url": "https://www.notion.com/templates",
  "templates": [
    {
      "categories": [
        {
          "name": "Company Planning",
          "slug": "company-planning"
        }
      ],
      "created_at": "2026-12-03T06:22:09.266Z",
      "creator": {
        "name": "System4Business Co",
        "url": "https://www.notion.com/@templatesforbusiness",
        "username": "templatesforbusiness"
      },
      "description": "Turn your business ambitions into actionable plans and stay focused on achieving measurable results in 2027.",
      "made_by": "community",
      "name": "2027 Agency Goals Planner",
      "public_site_url": "https://witty-replace-010.notion.site/2027-Agency-Goals-Planner-aa9eb5570f2783f885c60117f796b948",
      "slug": "2027-agency-goals-planner",
      "updated_at": "2026-12-03T06:22:09.266Z",
      "url": "https://www.notion.com/templates/2027-agency-goals-planner"
    }
  ],
  "total_count": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].name` | Display name of the template gallery category. |
| `categories[].slug` | URL-safe identifier for the category, used as the category parameter in requests. |
| `categories[].template_count` | Total number of templates indexed under the category. |
| `templates[].name` | Title of the template. |
| `templates[].slug` | Unique URL slug for the template. |
| `templates[].creator.name` | Display name of the user or organization that published the template. |
| `templates[].public_site_url` | URL to the public Notion site where the template can be previewed or duplicated. |
| `templates[].created_at` | ISO 8601 timestamp of when the template was published. |
| `templates[].categories[].slug` | Category or subcategory slug assigned to the template. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the gallery data was captured. |

### Notes

- Category pages return 24 templates per page and use 1-based pagination via the `page` parameter.
- Specifying an unknown or invalid `category` returns a `not_found` error.
- The `locale` parameter accepts standard locale codes (such as `en`, `fr`, `ja`) or regional aliases like `pt-br` and `zh`.
- To retrieve comprehensive details for a single template, pass its slug to [notion/get-template](get-template.md).
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/list-templates.json`](../../../catalog/models/notion/list-templates.json) · Store page: https://www.sandbase.ai/model/notion/list-templates
