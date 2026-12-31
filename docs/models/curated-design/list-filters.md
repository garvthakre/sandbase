# Curated Gallery Filters API: pricing, parameters and code examples

`curated-design/list-filters` · data API · Curated · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/curated.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=curated-design%2Flist-filters#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To pick a `category` for list_sites or a `slug` for list_shelf_sites, or to show what the gallery can be filtered by.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=curated-design%2Flist-filters#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=curated-design%2Flist-filters#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "curated-design/list-filters"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('curated-design/list-filters', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("curated-design/list-filters", {});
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
	result, err := c.Run(ctx, "curated-design/list-filters", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/curated-design/list-filters` with the body above minus `model`.

## Details

This endpoint returns the complete taxonomy and filter vocabulary used across the design gallery, including industries, styles, tags, and advanced site attributes. It requires no input parameters or request body. The response provides display names, URL slugs, and total site counts for each facet.

### Use cases

- Populate dropdown menus and filter bars for design gallery search interfaces.
- Obtain valid category slugs to supply to the curated-design/list-sites endpoint.
- Identify valid shelf slugs for querying curated collections through curated-design/list-shelf-sites.
- Track the distribution and total counts of curated websites across industries and visual styles.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/curated-design/list-filters" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "industries": [
    {
      "count": 603,
      "name": "Agency",
      "slug": "agency"
    }
  ],
  "observed_at_ms": 1798475664054,
  "pro_only": {
    "attributes": [
      {
        "count": 124,
        "name": "Accessible",
        "slug": "accessible"
      }
    ],
    "illustrations": [
      {
        "count": 323,
        "name": "3D",
        "slug": "3d"
      }
    ]
  },
  "source_url": "https://curated.design/inspiration/",
  "styles": [
    {
      "count": 1105,
      "name": "Animated",
      "slug": "animated"
    }
  ],
  "tags": [
    {
      "count": 58,
      "name": "AI",
      "slug": "ai"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `industries[].name` | Display name of the industry sector. |
| `industries[].slug` | URL-safe identifier string used to filter sites by industry. |
| `industries[].count` | Total number of curated sites tagged with this industry. |
| `styles[].slug` | URL-safe identifier string representing the aesthetic style. |
| `tags[].name` | Label text for the specific site tag. |
| `pro_only.attributes[].slug` | URL-safe identifier for specialized feature attributes like accessibility or typography. |
| `pro_only.illustrations[].name` | Display name for illustration style classifications. |
| `observed_at_ms` | Unix timestamp in milliseconds recording when the filter counts were captured. |
| `source_url` | Direct URL to the public inspiration gallery where these shelves are hosted. |

### Notes

- This endpoint takes an empty JSON object `{}` and requires no parameters.
- Slugs returned in `industries`, `styles`, and `tags` can be passed as filtering parameters into [curated-design/list-sites](list-sites.md) and [curated-design/list-shelf-sites](list-shelf-sites.md).
- Facets nested under `pro_only` (attributes and illustrations) are provided for reference and cataloging.
- Data comes from Curated and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/curated-design/list-filters.json`](../../../catalog/models/curated-design/list-filters.json) · Store page: https://www.sandbase.ai/model/curated-design/list-filters
