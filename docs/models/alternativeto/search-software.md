# AlternativeTo Search Software API: pricing, parameters and code examples

`alternativeto/search-software` · data API · AlternativeTo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alternativeto.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alternativeto%2Fsearch-software#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Start here to resolve a product name to its url_name, then call get_software for details (structured license, pricing, rating, links) or get_alternatives for its alternatives.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alternativeto%2Fsearch-software#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alternativeto%2Fsearch-software#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alternativeto/search-software", "query": "photoshop"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alternativeto/search-software', {'query': 'photoshop'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alternativeto/search-software", {
  "query": "photoshop"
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
	result, err := c.Run(ctx, "alternativeto/search-software", sandbase.Params{
		"query": "photoshop",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alternativeto/search-software` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass the returned next_cursor to continue.  |
| `query` | string | yes | Free text; the site also matches name aliases (e.g. PS for Photoshop).  |

## Details

This API searches the AlternativeTo software catalog by name or keyword and returns matching applications with summary metadata like platform support, like counts, and license cost tiers. It requires a text query and accepts an optional 1-based page number. Use this endpoint to discover applications and resolve product names to standard slugs.

### Use cases

- Resolve user-entered product names or common abbreviations to a canonical url_name slug.
- Check basic licensing models and cost categories across a set of search results.
- Filter software options based on supported desktop, mobile, or web platforms.
- Retrieve alternative counts and like metrics to gauge software popularity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alternativeto/search-software" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "photoshop"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | 1-based page; pass the returned next_cursor to continue. |
| `query` | string | Yes | Free text; the site also matches name aliases (e.g. PS for Photoshop). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "observed_at_ms": 1798475222623,
  "paging": {
    "has_next": true,
    "page": 1,
    "page_size": 15,
    "total_count": 122,
    "total_pages": 9
  },
  "query": "photoshop",
  "results": [
    {
      "alerts": [],
      "alternatives_count": 296,
      "company": null,
      "icon_url": "https://img.alternativeto.net/icons/140/adobe-photoshop_364116.svg",
      "id": "41eec4ca-513b-4dd4-a31f-e43e0d8e5b45",
      "is_discontinued": false,
      "license": null,
      "license_cost": "Paid",
      "license_model": "Proprietary",
      "likes": 2479,
      "name": "Adobe Photoshop",
      "platforms": [
        {
          "name": "Windows",
          "platform_type": "desktop",
          "url_name": "windows"
        }
      ],
      "rating": null,
      "release_date": "1990-02-19T00:00:00Z",
      "review_count": 80,
      "short_description": "Adobe Photoshop is Adobe's professional raster graphics editor and the long-standing industry standard for photo editing, retouching, compositing, digital pa...",
      "tag_line": "Adobe Photoshop is the industry-standard, raster-based image editing and graphic design software developed by Adobe.",
      "url": "https://alternativeto.net/software/adobe-photoshop/about/",
      "url_name": "adobe-photoshop"
    }
  ],
  "source_url": "https://alternativeto.net/browse/search/?q=photoshop"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `paging.total_count` | Total number of software applications matching the search query across all pages. |
| `results[].url_name` | The unique URL slug for the software, used as an identifier in downstream lookups. |
| `results[].license_cost` | High-level pricing tier for the software, such as Paid or Freemium. |
| `results[].license_model` | Licensing structure of the software, such as Proprietary or Open Source. |
| `results[].likes` | Total count of user likes registered on AlternativeTo for this product. |
| `results[].alternatives_count` | Total count of alternative software listings cataloged for this product. |
| `results[].platforms[].name` | Human-readable name of an operating system or environment supported by the software. |
| `results[].release_date` | Initial release timestamp of the software formatted as an ISO 8601 UTC string. |

### Notes

- Results are paginated at 15 items per page using the 1-based 'page' parameter.
- The fields 'license', 'rating', and 'company' are always null in search responses; call [alternativeto/get-software](get-software.md) using the returned 'url_name' to retrieve them.
- Use the 'url_name' field to fetch comparable tools directly through [alternativeto/get-alternatives](get-alternatives.md).
- The search query supports product aliases and abbreviations, such as 'PS' for Photoshop.
- Data comes from AlternativeTo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alternativeto/search-software.json`](../../../catalog/models/alternativeto/search-software.json) · Store page: https://www.sandbase.ai/model/alternativeto/search-software
