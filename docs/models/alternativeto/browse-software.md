# AlternativeTo Software Catalog API: pricing, parameters and code examples

`alternativeto/browse-software` · data API · AlternativeTo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alternativeto.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alternativeto%2Fbrowse-software#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Explore a category or feature across the catalog rather than alternatives to one product.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alternativeto%2Fbrowse-software#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alternativeto%2Fbrowse-software#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alternativeto/browse-software"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alternativeto/browse-software', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alternativeto/browse-software", {});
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
	result, err := c.Run(ctx, "alternativeto/browse-software", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/alternativeto/browse-software` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `tag` | string |  | Category, subcategory or feature slug (e.g. note-taking, social-network, photo-editor). Pattern: ^[A-Za-z0-9._-]+$.  |
| `page` | number |  | 1-based page; pass the returned next_cursor to continue.  |
| `sort` | string |  | Site sort options beyond the default ranking.  |
| `feature` | string |  | Feature filter url_name (e.g. note-taking, privacy-focused, ad-free). Pattern: ^[A-Za-z0-9._-]+$.  |
| `license` | string |  | License filter url_name (e.g. free, opensource, gpl-3.0, mit). Pattern: ^[A-Za-z0-9._-]+$.  |
| `platform` | string |  | Platform filter url_name from a previous result's platforms[].url_name or filters.platforms (e.g. android, windows, mac, linux, online, self-hosted). Pattern: ^[A-Za-z0-9._-]+$.  |

## Details

This API returns a paginated catalog of software applications filtered by tags, platforms, licenses, or feature sets. It accepts optional slug-based filter criteria such as category tags, operating system platforms, licensing types, and sort orders. Each response provides software summaries, user ratings, license specifications, and developer information.

### Use cases

- List open-source note-taking tools compatible with Linux.
- Retrieve the most-liked photo editors sorted by user appreciation.
- Catalog applications operating under a specific license like GPL-2.0 or MPL-2.0.
- Explore top-rated desktop software within a specific functional category.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alternativeto/browse-software" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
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
| `tag` | string | No | Category, subcategory or feature slug (e.g. note-taking, social-network, photo-editor). Pattern: ^[A-Za-z0-9._-]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "filters_applied": {
    "feature": null,
    "license": null,
    "platform": null,
    "sort": null,
    "tag": null
  },
  "observed_at_ms": 1798475221360,
  "paging": {
    "has_next": true,
    "page": 1,
    "page_size": 25,
    "total_count": 155654,
    "total_pages": 6227
  },
  "results": [
    {
      "alerts": [],
      "alternatives_count": 291,
      "company": {
        "country_code": "US",
        "name": "Mozilla Foundation",
        "number_of_apps": 84,
        "region": "Americas",
        "url": "https://www.mozilla.org",
        "url_name": "mozilla-foundation"
      },
      "icon_url": "https://img.alternativeto.net/icons/140/firefox_232783.svg",
      "id": "3417ac22-35b4-4a57-95be-081b865cc50b",
      "is_discontinued": false,
      "license": {
        "family": "mpl",
        "long_name": "Mozilla Public License 2.0",
        "more_info_url": "https://choosealicense.com/licenses/mpl-2.0/",
        "spdx_id": "MPL-2.0",
        "url_name": "mpl-2.0"
      },
      "license_cost": "Free",
      "license_model": "Open Source",
      "likes": 7890,
      "name": "Mozilla Firefox",
      "platforms": [
        {
          "name": "Windows",
          "platform_type": "desktop",
          "url_name": "windows"
        }
      ],
      "rating": {
        "count": 291,
        "value": 4.2
      },
      "release_date": "2004-11-09T00:00:00Z",
      "review_count": 283,
      "short_description": "Open-source browser from Mozilla with tracking protection, a free built-in VPN, tab groups, Split View and encrypted cross-device sync.",
      "tag_line": null,
      "url": "https://alternativeto.net/software/firefox/about/",
      "url_name": "firefox"
    }
  ],
  "source_url": "https://alternativeto.net/browse/all/",
  "title": "All Apps"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `paging.page` | Current 1-based page number in the result set. |
| `paging.total_count` | Total number of software applications matching the applied filters. |
| `results[].id` | Unique UUID string identifier for the application. |
| `results[].name` | Display name of the software application. |
| `results[].likes` | Total number of user upvotes or likes received. |
| `results[].rating.value` | Average user rating score on a scale up to 5.0. |
| `results[].license.spdx_id` | Standard SPDX identifier for the application's software license, or null if unassigned. |
| `results[].platforms[].url_name` | Slug identifier for an operating system or environment supported by the app. |
| `results[].company.name` | Name of the company or organization responsible for developing the software. |

### Notes

- Pagination returns fixed pages of 25 applications; increment the 1-based `page` parameter while `paging.has_next` is true to fetch subsequent results.
- Filter parameters (`feature`, `license`, `platform`, `tag`) require slug-formatted identifiers matching the regular expression `^[A-Za-z0-9._-]+$`.
- To find direct competitors for a single known application rather than browsing catalog-wide, use [alternativeto/get-alternatives](get-alternatives.md).
- To fetch detailed profiles, external links, and media for a specific application, pass `results[].url_name` to [alternativeto/get-software](get-software.md).
- Data comes from AlternativeTo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alternativeto/browse-software.json`](../../../catalog/models/alternativeto/browse-software.json) · Store page: https://www.sandbase.ai/model/alternativeto/browse-software
