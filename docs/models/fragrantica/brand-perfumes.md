# Fragrantica Brand Perfumes API: pricing, parameters and code examples

`fragrantica/brand-perfumes` · data API · Fragrantica · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fragrantica.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fragrantica%2Fbrand-perfumes#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Finding a perfume by brand and name, or ranking a brand's perfumes by how much they are reviewed.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fragrantica%2Fbrand-perfumes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fragrantica%2Fbrand-perfumes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fragrantica/brand-perfumes", "brand": "Creed"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fragrantica/brand-perfumes', {'brand': 'Creed'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fragrantica/brand-perfumes", {
  "brand": "Creed"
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
	result, err := c.Run(ctx, "fragrantica/brand-perfumes", sandbase.Params{
		"brand": "Creed",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fragrantica/brand-perfumes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `name` | string |  | Keep perfumes whose name contains this text, ignoring case, e.g. sauvage.  |
| `page` | number |  | 1-based.  |
| `sort` | string |  | Default name.  |
| `brand` | string | yes | One brand, as Fragrantica writes it in plain letters: Dior, Tom Ford or Tom-Ford. Put the perfume in name. If unsure, take slug from brands.  |
| `limit` | number |  | Perfumes per page, default 100.  |
| `gender` | string |  | Gender.  |

## Details

This API returns all perfumes listed under a specific brand on Fragrantica, along with brand metadata such as parent company, country of origin, and total catalog size. A brand name or slug is required for every request, with optional parameters to filter by perfume name or gender, and sort by name, release year, or review volume.

### Use cases

- List the entire fragrance catalog of a specific brand.
- Rank a brand's perfumes by total review count to identify its most discussed products.
- Filter a brand's offerings by gender or name substring to locate a specific release.
- Collect perfume identifiers and URLs to fetch detailed fragrance notes or reviews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fragrantica/brand-perfumes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"brand": "Creed"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `brand` | string | Yes | One brand, as Fragrantica writes it in plain letters: Dior, Tom Ford or Tom-Ford. Put the perfume in name. If unsure, take slug from brands. |
| `gender` | string | No | Gender. |
| `limit` | number | No | Perfumes per page, default 100. |
| `name` | string | No | Keep perfumes whose name contains this text, ignoring case, e.g. sauvage. |
| `page` | number | No | 1-based. |
| `sort` | string | No | Default name. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "brand": {
    "country": "France",
    "name": "Creed",
    "parent_company": "Kering",
    "perfume_count": 113,
    "slug": "Creed",
    "url": "https://www.fragrantica.com/designers/Creed.html"
  },
  "count": 100,
  "matched_count": 113,
  "next_page": 2,
  "observed_at_ms": 1798474102259,
  "page": 1,
  "results": [
    {
      "brand": "Creed",
      "discontinued": false,
      "gender": "female",
      "launch_year": 2001,
      "name": "2000 Fleurs",
      "perfume_id": 3806,
      "review_count": 20,
      "url": "https://www.fragrantica.com/perfume/Creed/2000-Fleurs-3806.html"
    }
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `brand.country` | Country where the brand is headquartered. |
| `brand.parent_company` | Corporate conglomerate or parent organization that owns the brand. |
| `matched_count` | Total number of perfumes matching the brand and filter parameters across all pages. |
| `results[].perfume_id` | Unique integer identifier for the perfume on Fragrantica. |
| `results[].name` | Name of the fragrance. |
| `results[].gender` | Target audience category for the perfume, such as female, male, or unisex. |
| `results[].launch_year` | Four-digit release year of the fragrance. |
| `results[].review_count` | Total count of user reviews submitted for the fragrance. |
| `results[].discontinued` | Boolean flag indicating whether the perfume is no longer in production. |
| `results[].url` | Direct URL to the perfume's profile page on Fragrantica. |

### Notes

- The `brand` parameter is required; if the exact brand spelling is unknown, retrieve valid slugs using [fragrantica/brands](brands.md).
- Pagination uses 1-based indexing with the `page` parameter, defaulting to 100 items per page controlled via `limit`.
- Fragrance notes and user ratings are not included in this endpoint and must be fetched using [fragrantica/perfume](perfume.md) with the returned `perfume_id` or `url`.
- Data comes from Fragrantica and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fragrantica/brand-perfumes.json`](../../../catalog/models/fragrantica/brand-perfumes.json) · Store page: https://www.sandbase.ai/model/fragrantica/brand-perfumes
