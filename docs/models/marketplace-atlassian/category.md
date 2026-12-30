# Atlassian Marketplace Category API: pricing, parameters and code examples

`marketplace-atlassian/category` · data API · Atlassian Marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/atlassian-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketplace-atlassian%2Fcategory#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Browse a category (admin-tools, content-communication, data-analytics, project-management, software-development, ...) or a collection (best-seller, spotlight, rising-star, artificial-intelligence, atlassian-rovo,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fcategory#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fcategory#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketplace-atlassian/category", "slug": "admin-tools"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketplace-atlassian/category', {'slug': 'admin-tools'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketplace-atlassian/category", {
  "slug": "admin-tools"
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
	result, err := c.Run(ctx, "marketplace-atlassian/category", sandbase.Params{
		"slug": "admin-tools",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketplace-atlassian/category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | https://marketplace.atlassian.com/categories/{slug} or /collections/{slug}; alternative to slug and kind.  |
| `kind` | string |  | category (default) or collection.  |
| `page` | number |  | 0-based page; default 0.  |
| `slug` | string |  | Category or collection slug, e.g. admin-tools or best-seller. Pattern: ^[a-z0-9][a-z0-9-]{0,80}$.  |
| `sort` | string |  | Ordering; default relevance (the site's relevance, releaseDate, recentGrossTotal, deltaInstalls, ratingsScore).  |
| `hosting` | string |  | Hosting filter: cloud, server or data_center.  |
| `product` | string |  | Host product key filter (parentApplicationKeys), e.g. jira, confluence, jira-service-management, bitbucket, compass, bamboo, crowd. Pattern: ^[a-z][a-z0-9-]{0,40}$.  |
| `page_size` | number |  | Results per page, 1-50; default 18 (the site's page size).  |

## Details

This API retrieves details and a paginated list of apps for a specified Atlassian Marketplace category or curated collection. Requests require a category or collection slug, or a full Atlassian Marketplace URL, with optional filters for target product, hosting model, and sort order. It returns category metadata, search tag identifiers, pagination metrics, and matched apps with installation and review statistics.

### Use cases

- List top-ranking apps in specific categories like admin-tools or project-management.
- Track popular or featured apps featured in curated collections such as spotlight or best-seller.
- Filter category listings by hosting type to compare Cloud, Server, and Data Center offerings.
- Extract category tag_ids to execute advanced filtering using the marketplace search endpoint.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketplace-atlassian/category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "admin-tools"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `hosting` | string | No | Hosting filter: cloud, server or data_center. |
| `kind` | string | No | category (default) or collection. |
| `page` | number | No | 0-based page; default 0. |
| `page_size` | number | No | Results per page, 1-50; default 18 (the site's page size). |
| `product` | string | No | Host product key filter (parentApplicationKeys), e.g. jira, confluence, jira-service-management, bitbucket, compass, bamboo, crowd. Pattern: ^[a-z][a-z0-9-]{0,40}$. |
| `slug` | string | No | Category or collection slug, e.g. admin-tools or best-seller. Pattern: ^[a-z0-9][a-z0-9-]{0,80}$. |
| `sort` | string | No | Ordering; default relevance (the site's relevance, releaseDate, recentGrossTotal, deltaInstalls, ratingsScore). |
| `url` | string | No | https://marketplace.atlassian.com/categories/{slug} or /collections/{slug}; alternative to slug and kind. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "apps": [
    {
      "app_id": "1212161",
      "app_key": "com.intenso.jira.plugins.jsd-extender",
      "hosting": [
        "cloud"
      ],
      "name": "Extension for Jira Service Management",
      "stats": {
        "billing_model": "linked",
        "categories": [
          "IT support and service"
        ],
        "cloud_fortified": "approved",
        "free_starter_tier": "disabled",
        "installs": {
          "active": 5033,
          "active_per_hosting": {
            "cloud": 3298,
            "data_center": 1224,
            "server": 511
          },
          "bundled": false,
          "delta_installs": -194,
          "downloads": 205332
        },
        "keywords": [
          "IT Support"
        ],
        "marketing_labels": [
          "Spotlight"
        ],
        "paid": true,
        "ratings": {
          "average_stars": 4.5882354,
          "average_stars_per_hosting": {
            "cloud": 4.383928571428571,
            "data_center": 4.958333333333333,
            "server": 4.623287671232877
          },
          "review_count": 153,
          "review_count_per_hosting": {
            "cloud": 56,
            "data_center": 24,
            "server": 73
          },
          "score": 4.356553594041387
        },
        "released_at_ms": 1400580332117
      },
      "tagline": "Make sure your request forms include all the information agents need to assist customers better",
      "url": "https://marketplace.atlassian.com/apps/1212161",
      "vendor": {
        "name": "Deviniti",
        "partner_tier": "platinum",
        "url": "https://marketplace.atlassian.com/vendors/39038",
        "vendor_id": "39038"
      }
    }
  ],
  "description": "Streamline your system management with finesse. Explore apps designed for managing, optimizing, and configuring Atlassian products to meet your team’s unique...",
  "hosting": null,
  "id": "admin-tools",
  "kind": "category",
  "name": "Administrative tools",
  "next_page": 1,
  "observed_at_ms": 1798477933145,
  "page": 0,
  "page_size": 18,
  "product": null,
  "search_index": "marketplace_plugins_prod_v4",
  "slug": "admin-tools",
  "sort": "relevance",
  "source_url": "https://marketplace.atlassian.com/categories/admin-tools",
  "tag_ids": [
    "53e537ed-a1fd-48da-a3f4-dd9349112787"
  ],
  "title": "Administrative tools",
  "total_hits": 2635,
  "total_pages": 147
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Display name of the retrieved marketplace category or collection. |
| `tag_ids[]` | UUID search tag identifiers used by the marketplace to filter applications belonging to this category or collection. |
| `total_hits` | Total number of applications found matching the category criteria and applied filters. |
| `apps[].app_id` | Unique numerical identifier for the marketplace application as a string. |
| `apps[].hosting[]` | Supported deployment hosting types for the app, such as cloud, server, or data_center. |
| `apps[].stats.installs.active` | Total count of current active installations across all hosting types. |
| `apps[].stats.ratings.average_stars` | Average user rating score on a 1 to 5 star scale. |
| `apps[].stats.released_at_ms` | Initial release timestamp of the application in milliseconds since Unix epoch. |
| `apps[].vendor.vendor_id` | Unique numerical identifier of the developer or organization publishing the app. |

### Notes

- Pagination is 0-based via the `page` parameter, returning up to 50 results per request as specified by `page_size` (defaults to 18).
- Specify either `slug` and `kind` (defaulting to "category") or provide the full web address using `url`.
- Returned `tag_ids` can be passed into [marketplace-atlassian/search](search.md) to execute custom searches with secondary filters.
- Detailed app profiles and version histories can be looked up using [marketplace-atlassian/app](app.md) with the returned `app_id`.
- Data comes from Atlassian Marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketplace-atlassian/category.json`](../../../catalog/models/marketplace-atlassian/category.json) · Store page: https://www.sandbase.ai/model/marketplace-atlassian/category
