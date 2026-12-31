# AlternativeTo Product Alternatives API: pricing, parameters and code examples

`alternativeto/get-alternatives` · data API · AlternativeTo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alternativeto.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alternativeto%2Fget-alternatives#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When the user asks for alternatives to a known product; chain from search_software's url_name.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alternativeto%2Fget-alternatives#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alternativeto%2Fget-alternatives#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alternativeto/get-alternatives", "url_name": "adobe-photoshop"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alternativeto/get-alternatives', {'url_name': 'adobe-photoshop'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alternativeto/get-alternatives", {
  "url_name": "adobe-photoshop"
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
	result, err := c.Run(ctx, "alternativeto/get-alternatives", sandbase.Params{
		"url_name": "adobe-photoshop",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alternativeto/get-alternatives` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; pass the returned next_cursor to continue.  |
| `sort` | string |  | Site sort options beyond the default ranking.  |
| `feature` | string |  | Feature filter url_name (e.g. note-taking, privacy-focused, ad-free). Pattern: ^[A-Za-z0-9._-]+$.  |
| `license` | string |  | License filter url_name (e.g. free, opensource, gpl-3.0, mit). Pattern: ^[A-Za-z0-9._-]+$.  |
| `platform` | string |  | Platform filter url_name from a previous result's platforms[].url_name or filters.platforms (e.g. android, windows, mac, linux, online, self-hosted). Pattern: ^[A-Za-z0-9._-]+$.  |
| `url_name` | string | yes | App slug (e.g. reddit) or a pasted https://alternativeto.net/software/{slug}/ URL.  |

## Details

Returns software alternatives for a specified application, including metadata for the target product, available filters with item counts, and user opinions comparing each alternative. It requires the target application's slug or URL, with optional parameters to filter by platform, license, or feature, and sort by metrics such as likes.

### Use cases

- Find open-source replacements for proprietary desktop tools like Photoshop.
- Filter alternatives to an application to find options compatible with Linux.
- Review top user opinions comparing competing software products.
- Populate software recommendation directories with counts of available alternatives by category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alternativeto/get-alternatives" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url_name": "adobe-photoshop"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feature` | string | No | Feature filter url_name (e.g. note-taking, privacy-focused, ad-free). Pattern: ^[A-Za-z0-9._-]+$. |
| `license` | string | No | License filter url_name (e.g. free, opensource, gpl-3.0, mit). Pattern: ^[A-Za-z0-9._-]+$. |
| `page` | number | No | 1-based page; pass the returned next_cursor to continue. |
| `platform` | string | No | Platform filter url_name from a previous result's platforms[].url_name or filters.platforms (e.g. android, windows, mac, linux, online, self-hosted). Pattern: ^[A-Za-z0-9._-]+$. |
| `sort` | string | No | Site sort options beyond the default ranking. |
| `url_name` | string | Yes | App slug (e.g. reddit) or a pasted https://alternativeto.net/software/{slug}/ URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "alternatives": [
    {
      "alerts": [],
      "alternative_id": "54c8fe6e-19a8-4bac-bed2-ea7277b9205c",
      "alternatives_count": 253,
      "company": null,
      "icon_url": "https://img.alternativeto.net/icons/140/gimp_250279.svg",
      "id": "7db30a9c-d531-4a49-b106-b793c5d7fb1c",
      "is_discontinued": false,
      "license": {
        "family": "gpl",
        "long_name": "GNU General Public License v3.0",
        "more_info_url": "https://choosealicense.com/licenses/gpl-3.0/",
        "spdx_id": "GPL-3.0",
        "url_name": "gpl-3.0"
      },
      "license_cost": "Free",
      "license_model": "Open Source",
      "likes": 4921,
      "name": "GIMP",
      "opinion_count": 116,
      "platforms": [
        {
          "name": "Windows",
          "platform_type": "desktop",
          "url_name": "windows"
        }
      ],
      "rating": null,
      "release_date": "2009-02-27T00:00:00Z",
      "review_count": 0,
      "short_description": "Free open-source suite offering advanced photo retouching, image composition, original artwork creation, batch processing, plugin support, custom scripting, ...",
      "tag_line": null,
      "top_opinions": [
        {
          "added_date": "2025-04-28T07:19:00Z",
          "agree": 3,
          "disagree": 0,
          "id": "1205986",
          "mood": "Positive",
          "text": "The newest version of GIMP is a huge improvement and make it more look like PS"
        }
      ],
      "url": "https://alternativeto.net/software/gimp/about/",
      "url_name": "gimp"
    }
  ],
  "filters": {
    "features": [
      {
        "children": [],
        "count": 177,
        "name": "Image Editors",
        "url_name": "image-editor"
      }
    ],
    "licenses": [
      {
        "children": [],
        "count": 199,
        "name": "Free",
        "url_name": "free"
      }
    ],
    "origins": [
      {
        "children": [],
        "count": 84,
        "name": "Europe",
        "url_name": "europe"
      }
    ],
    "platforms": [
      {
        "children": [],
        "count": 161,
        "name": "Windows",
        "url_name": "windows"
      }
    ]
  },
  "filters_applied": {
    "feature": null,
    "license": null,
    "platform": null,
    "sort": null
  },
  "list_last_modified": "2026-12-27T20:33:00Z",
  "main_item": {
    "alerts": [],
    "alternatives_count": 297,
    "company": {
      "country_code": "US",
      "name": "Adobe",
      "number_of_apps": 112,
      "region": "Americas",
      "url": "https://www.adobe.com",
      "url_name": "adobe"
    },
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
  },
  "observed_at_ms": 1798478047897,
  "paging": {
    "has_next": true,
    "page": 1,
    "page_size": 12,
    "total_count": 296,
    "total_pages": 25
  },
  "source_url": "https://alternativeto.net/software/adobe-photoshop/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `main_item.name` | Name of the target software for which alternatives were requested. |
| `main_item.alternatives_count` | Total number of recorded alternative products for the main item. |
| `alternatives[].name` | Display name of an alternative software product. |
| `alternatives[].license_cost` | Pricing tier of the alternative, such as 'Free' or 'Paid'. |
| `alternatives[].likes` | Total user likes or upvotes received by the alternative. |
| `alternatives[].platforms[].url_name` | URL-safe identifier for an operating system or environment supported by the alternative. |
| `alternatives[].top_opinions[].mood` | Sentiment label for a user comparison comment, such as 'Positive' or 'Negative'. |
| `filters.platforms[].count` | Number of alternative software options available under a specific platform filter. |
| `filters_applied.sort` | Active sorting order applied to the list of alternatives, or null if using the default ranking. |

### Notes

- Pass a software slug (e.g., 'adobe-photoshop') or a full AlternativeTo URL to `url_name`; slugs can be resolved first using [alternativeto/search-software](search-software.md).
- Results are paginated with 12 alternatives per page; pass 1-based integers to the `page` parameter to advance through results.
- Filter slugs for `platform`, `license`, and `feature` match the `url_name` properties returned in the `filters` object.
- Data comes from AlternativeTo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alternativeto/get-alternatives.json`](../../../catalog/models/alternativeto/get-alternatives.json) · Store page: https://www.sandbase.ai/model/alternativeto/get-alternatives
