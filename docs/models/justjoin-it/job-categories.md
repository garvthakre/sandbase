# Just Join IT Job Categories API: pricing, parameters and code examples

`justjoin-it/job-categories` · data API · Just Join IT · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/just-join-it.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=justjoin-it%2Fjob-categories#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Look up the category keys that search_offers, suggest and offer_facets accept.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fjob-categories#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=justjoin-it%2Fjob-categories#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "justjoin-it/job-categories"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('justjoin-it/job-categories', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("justjoin-it/job-categories", {});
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
	result, err := c.Run(ctx, "justjoin-it/job-categories", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/justjoin-it/job-categories` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lang` | string |  | Language of display names and descriptions; default en.  |

## Details

This API returns the full dictionary of job categories from Just Join IT, including machine-readable keys, display names, localized descriptions, and web listing URLs. It accepts an optional language parameter to return text fields in English or Polish.

### Use cases

- Look up valid category keys required to filter search results in job listing endpoints.
- Populate category dropdowns, navigation sidebars, and tech stack filters in recruiting applications.
- Display localized category names and role descriptions in user interfaces.
- Map internal job classification taxonomies to Just Join IT category keys and SEO slugs.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/justjoin-it/job-categories" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `lang` | string | No | Language of display names and descriptions; default en. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "categories": [
    {
      "children": [],
      "core_id": 13,
      "description": "Roles for IT systems administrators maintaining infrastructure and server environments.",
      "display_name": "Admin",
      "is_static": false,
      "key": "admin",
      "listing_url": "https://justjoin.it/job-offers/all-locations/admin",
      "order": 14,
      "parent_key": null,
      "seo_slug": "admin"
    }
  ],
  "count": 26,
  "lang": "en",
  "observed_at_ms": 1798441608322,
  "source": "justjoin.it",
  "source_url": "https://justjoin.it/api/candidate-api/job-categories?lang=en"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `categories[].key` | Unique string identifier for the category, used as a filter value in search endpoints. |
| `categories[].display_name` | Human-readable label for the category in the requested language. |
| `categories[].description` | Summary describing the types of roles included in the category. |
| `categories[].core_id` | Internal numeric identifier for the category. |
| `categories[].seo_slug` | URL slug used for public category paths. |
| `categories[].listing_url` | Direct URL to the category job board page on justjoin.it. |
| `categories[].order` | Integer indicating the default display order for the category. |
| `count` | Total number of category entries returned in the categories array. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the category dictionary was captured. |

### Notes

- Set the `lang` parameter to `en` (default) or `pl` to control the language of `display_name` and `description`.
- Category keys from `categories[].key` can be passed into [justjoin-it/search-offers](search-offers.md) and [justjoin-it/offer-facets](offer-facets.md).
- The response returns all categories in a single list without pagination.
- Data comes from Just Join IT and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/justjoin-it/job-categories.json`](../../../catalog/models/justjoin-it/job-categories.json) · Store page: https://www.sandbase.ai/model/justjoin-it/job-categories
