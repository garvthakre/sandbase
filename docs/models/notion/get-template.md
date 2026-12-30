# Notion Docs, Help Center, Get Template API: pricing, parameters and code examples

`notion/get-template` · data API · Notion Docs, Help Center, · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/notion-docs-help-center.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=notion%2Fget-template#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To read what a Notion template contains and who made it, or to monitor a template for updates (`updated_at`).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fget-template#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=notion%2Fget-template#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "notion/get-template", "slug": "pomodorotracker"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('notion/get-template', {'slug': 'pomodorotracker'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("notion/get-template", {
  "slug": "pomodorotracker"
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
	result, err := c.Run(ctx, "notion/get-template", sandbase.Params{
		"slug": "pomodorotracker",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/notion/get-template` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A www.notion.com/templates/ URL, as an alternative to `slug`. A localized URL (`/he/templates/...`) selects its locale.  |
| `slug` | string |  | Template slug, e.g. `pomodorotracker`.  |
| `locale` | string |  | Gallery locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and…  |

## Details

This API retrieves detailed metadata and text content for a single template listed in the Notion template gallery. It requires either a template `slug` (with an optional `locale`) or a complete template `url`. The response includes the template title, description, plain-text body, creator profile, category taxonomy, user ratings, install metrics, and preview links.

### Use cases

- Display detailed template descriptions, screenshots, and live preview links in a productivity tool or catalog.
- Monitor template maintenance and freshness by tracking changes to the `updated_at` timestamp.
- Track community adoption and engagement through cumulative install counts and review ratings.
- Retrieve localized template descriptions and category classifications for non-English gallery regions.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/notion/get-template" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "pomodorotracker"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `locale` | string | No | Gallery locale: `en` (default) or one of `ar`, `da`, `de`, `en-gb`, `es`, `es-es`, `fi`, `fr`, `he`, `id`, `it`, `ja`, `ko`, `nb`, `nl`, `pt`, `sv`, `th`, `vi`, `zh-cn`, `zh-tw`. Aliases such as `zh`, `pt-br` and `en-au` map to their site locale. Must agree with a localized `url`. |
| `slug` | string | No | Template slug, e.g. `pomodorotracker`. |
| `url` | string | No | A www.notion.com/templates/ URL, as an alternative to `slug`. A localized URL (`/he/templates/...`) selects its locale. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "body": "Stay focused and maximize your study time with this Pomodoro session template. Track your work intervals, start and end times, and progress all in one place....",
  "categories": [
    {
      "name": "Study Planner",
      "slug": "study-planner"
    }
  ],
  "created_at": "2025-07-29T05:10:16.511Z",
  "creator": {
    "name": "Immi",
    "url": "https://www.notion.com/@immilabs",
    "username": "immilabs"
  },
  "description": "Boost your productivity with this Pomodoro study session template. Easily track your timed sessions, start/end times, and progress. All with handy shortcuts ...",
  "image_url": "https://s3-us-west-2.amazonaws.com/public.notion-static.com/template/3ffee57a-867f-4ba5-aa28-ea63b8ce1a22/1753609510361/desktop.jpg",
  "installation_count": 16894,
  "locale": "en-US",
  "made_by": "community",
  "name": "Pomodoro Tracker",
  "observed_at_ms": 1798477949638,
  "public_site_url": "https://reflective-relative-d56.notion.site/Study-Sessions-23b014f381f6802bb264eab82e6c39cf",
  "rating": {
    "average": 4.76,
    "count": 92
  },
  "slug": "pomodorotracker",
  "updated_at": "2026-08-10T18:33:08.302Z",
  "url": "https://www.notion.com/templates/pomodorotracker"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The title of the Notion template. |
| `body` | The full plain-text listing body describing the template's contents and usage. |
| `creator.name` | The display name of the template author or organization. |
| `categories[].slug` | The URL-safe identifier for each category assigned to the template. |
| `installation_count` | The total number of template installs recorded by Notion. |
| `rating.average` | The average user review score. |
| `public_site_url` | The public notion.site URL used for interactive web previews of the template. |
| `updated_at` | The ISO 8601 timestamp indicating when the template was last modified. |
| `locale` | The language and region code of the returned content, such as `en-US`. |

### Notes

- You can identify a template with either a `slug` or a full `url`. If you supply a localized URL, any provided `locale` parameter must match.
- If a template has not been translated into the requested `locale`, the API returns the `en-US` record with localized category names.
- Unrecognized slugs or URLs return a `not_found` error status.
- To discover available slugs and categories, query [notion/list-templates](list-templates.md).
- Data comes from Notion Docs, Help Center, and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/notion/get-template.json`](../../../catalog/models/notion/get-template.json) · Store page: https://www.sandbase.ai/model/notion/get-template
