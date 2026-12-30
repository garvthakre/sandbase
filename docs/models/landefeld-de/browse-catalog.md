# Landefeld industrial parts catalogue Browse Catalog API: pricing, parameters and code examples

`landefeld-de/browse-catalog` · data API · Landefeld industrial parts catalogue · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/landefeld-industrial-parts-catalogue.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=landefeld-de%2Fbrowse-catalog#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browsing the catalogue top-down when no search term is known; traversing to the article groups of a branch.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Fbrowse-catalog#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=landefeld-de%2Fbrowse-catalog#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "landefeld-de/browse-catalog"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('landefeld-de/browse-catalog', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("landefeld-de/browse-catalog", {});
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
	result, err := c.Run(ctx, "landefeld-de/browse-catalog", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/landefeld-de/browse-catalog` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a landefeld.de/.com catalogue page URL.  |
| `category_id` | string |  | Category GUID, with or without braces, e.g. `{1B405370-300B-4365-BE54-F9878DAB220F}`. Omit for the root.  |

## Details

This API retrieves one level of the Landefeld industrial parts catalogue tree, returning sub-categories, article groups, and article counts. Calling the endpoint with an empty request returns the root top-level categories, while providing a category GUID or page URL returns the children and breadcrumbs for that branch.

### Use cases

- Navigating the product catalogue hierarchy from the root down to specific component categories.
- Discovering article group IDs to query detailed item listings via the [landefeld-de/list-group-articles](list-group-articles.md) API.
- Monitoring total available article counts across major product segments.
- Building structured category navigation menus for industrial parts procurement applications.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/landefeld-de/browse-catalog" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category_id` | string | No | Category GUID, with or without braces, e.g. `{1B405370-300B-4365-BE54-F9878DAB220F}`. Omit for the root. |
| `url` | string | No | Alternatively a landefeld.de/.com catalogue page URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "category_id": null,
  "children": [
    {
      "article_count": 15903,
      "id": "{511073A9-C3E1-4858-8CF9-5CBAC659BE78}",
      "image_url": "https://www.landefeld.de/shop/media/kapitelbilder-startseite/1_leitungsverbinder.jpg",
      "title": "Leitungsverbinder (Steckanschlüsse, Verschraubungen & Schlauchtüllen)",
      "topseller": false,
      "type": "category",
      "url": "https://www.landefeld.de/katalog/de/leitungsverbinder-steckanschluesse-verschraubungen-schlauchtuellen-/%7B511073A9-C3E1-4858-8CF9-5CBAC659BE78%7D"
    }
  ],
  "count": 24,
  "country": "DE",
  "currency": "EUR",
  "description": null,
  "language": "de",
  "observed_at_ms": 1798474491859,
  "path": [],
  "title": "Landefeld",
  "url": "https://www.landefeld.de/de"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `category_id` | The GUID of the requested parent category, or null when requesting the root of the catalogue. |
| `title` | The display name of the current category level or store root. |
| `count` | The total number of direct child nodes returned in the children array. |
| `children[].id` | The GUID identifying the child category or article group, enclosed in braces. |
| `children[].title` | The German title and description of the child category or group. |
| `children[].article_count` | The total number of individual articles available within this branch. |
| `children[].type` | The node classification, such as category. |
| `children[].image_url` | An absolute URL pointing to the representative preview image for the category. |
| `path` | An array of breadcrumb objects tracing the hierarchy from the root to the current category, empty at the root level. |
| `observed_at_ms` | The Unix timestamp in milliseconds when the category data was retrieved. |

### Notes

- To browse the catalogue root, submit an empty JSON object `{}` without parameters.
- The `category_id` parameter accepts GUID strings with or without enclosing curly braces.
- Alternatively, supply a full catalogue URL via the `url` parameter instead of specifying a `category_id`.
- Once you traverse to a leaf article group, use [landefeld-de/list-group-articles](list-group-articles.md) to retrieve the specific parts in that group.
- Data comes from Landefeld industrial parts catalogue and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/landefeld-de/browse-catalog.json`](../../../catalog/models/landefeld-de/browse-catalog.json) · Store page: https://www.sandbase.ai/model/landefeld-de/browse-catalog
