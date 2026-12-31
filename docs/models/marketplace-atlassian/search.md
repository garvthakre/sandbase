# Atlassian Marketplace App Search API: pricing, parameters and code examples

`marketplace-atlassian/search` · data API · Atlassian Marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/atlassian-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketplace-atlassian%2Fsearch#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discovery: find apps by keyword or browse a product/hosting/vendor/tag listing.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fsearch#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fsearch#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketplace-atlassian/search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketplace-atlassian/search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketplace-atlassian/search", {});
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
	result, err := c.Run(ctx, "marketplace-atlassian/search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketplace-atlassian/search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 0-based page; default 0.  |
| `paid` | boolean |  | true: paid apps only; false: free apps only; omitted: both.  |
| `sort` | string |  | Ordering; default relevance (the site's relevance, releaseDate, recentGrossTotal, deltaInstalls, ratingsScore).  |
| `query` | string |  | Free-text query; empty or omitted browses the catalog.  |
| `tag_id` | string |  | Restrict to one tag search-term UUID (from `category`.tag_ids). Pattern: ^[0-9a-fA-F-]{36}$.  |
| `hosting` | string |  | Hosting filter: cloud, server or data_center.  |
| `product` | string |  | Host product key filter (parentApplicationKeys), e.g. jira, confluence, jira-service-management, bitbucket, compass, bamboo, crowd. Pattern: ^[a-z][a-z0-9-]{0,40}$.  |
| `page_size` | number |  | Results per page, 1-50; default 18 (the site's page size).  |
| `vendor_id` | string |  | Restrict to one vendor (numeric id). Pattern: ^[0-9]{1,12}$.  |
| `cloud_fortified` | boolean |  | true: only apps in the Cloud Fortified trust program.  |

## Details

Searches and browses the Atlassian Marketplace app catalog using full-text search and faceted filters. Accepts optional parameters such as search keywords, product keys, hosting types, vendor IDs, tags, pricing models, and trust badges. Returns a paginated list of matching applications along with vendor metadata, review statistics, download totals, and active installation metrics.

### Use cases

- Discover Jira or Confluence applications matching specific functional keywords.
- List all apps offered by a specific vendor using their unique vendor ID.
- Monitor top-selling or trending apps filtered by Cloud Fortified status.
- Retrieve app identifiers to feed downstream lookups for versions, pricing, and reviews.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketplace-atlassian/search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cloud_fortified` | boolean | No | true: only apps in the Cloud Fortified trust program. |
| `hosting` | string | No | Hosting filter: cloud, server or data_center. |
| `page` | number | No | 0-based page; default 0. |
| `page_size` | number | No | Results per page, 1-50; default 18 (the site's page size). |
| `paid` | boolean | No | true: paid apps only; false: free apps only; omitted: both. |
| `product` | string | No | Host product key filter (parentApplicationKeys), e.g. jira, confluence, jira-service-management, bitbucket, compass, bamboo, crowd. Pattern: ^[a-z][a-z0-9-]{0,40}$. |
| `query` | string | No | Free-text query; empty or omitted browses the catalog. |
| `sort` | string | No | Ordering; default relevance (the site's relevance, releaseDate, recentGrossTotal, deltaInstalls, ratingsScore). |
| `tag_id` | string | No | Restrict to one tag search-term UUID (from `category`.tag_ids). Pattern: ^[0-9a-fA-F-]{36}$. |
| `vendor_id` | string | No | Restrict to one vendor (numeric id). Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "apps": [
    {
      "app_id": "1210933",
      "app_key": "com.mxgraph.confluence.plugins.diagramly",
      "hosting": [
        "cloud"
      ],
      "name": "draw.io Diagrams | UML, BPMN, AWS, ERD, & Flowcharts",
      "stats": {
        "billing_model": "linked",
        "categories": [
          "Design and diagramming"
        ],
        "cloud_fortified": "approved",
        "free_starter_tier": "disabled",
        "installs": {
          "active": 58324,
          "active_per_hosting": {
            "cloud": 49897,
            "data_center": 4989,
            "server": 3438
          },
          "bundled": false,
          "delta_installs": -457,
          "downloads": 706021
        },
        "keywords": [
          "Data Visualisation"
        ],
        "marketing_labels": [
          "Atlassian Gov Cloud"
        ],
        "paid": true,
        "ratings": {
          "average_stars": 4.8082643,
          "average_stars_per_hosting": {
            "cloud": 4.820520581113802,
            "data_center": 4.519230769230769,
            "server": 4.791105121293801
          },
          "review_count": 1210,
          "review_count_per_hosting": {
            "cloud": 826,
            "data_center": 13,
            "server": 371
          },
          "score": 4.754437887621303
        },
        "released_at_ms": 1342124474732
      },
      "tagline": "Create secure, user-friendly diagrams with the top-rated diagramming solution since 2013 and one of the first major apps on Forge",
      "url": "https://marketplace.atlassian.com/apps/1210933",
      "vendor": {
        "name": "Seibert - draw.io",
        "partner_tier": "platinum",
        "url": "https://marketplace.atlassian.com/vendors/1210578",
        "vendor_id": "1210578"
      }
    }
  ],
  "hosting": null,
  "next_page": 1,
  "observed_at_ms": 1798475207412,
  "page": 0,
  "page_size": 18,
  "product": null,
  "query": "",
  "sort": "relevance",
  "source_url": "https://marketplace.atlassian.com/search",
  "total_hits": 10516,
  "total_pages": 585
}
```

### Response fields

| Field | Meaning |
|---|---|
| `apps[].app_id` | Unique numeric identifier string for the marketplace application. |
| `apps[].app_key` | Reverse-DNS style unique key identifying the app plugin. |
| `apps[].hosting[]` | Supported deployment models for the app, such as cloud, server, or data_center. |
| `apps[].stats.installs.active` | Total count of current active installations across all hosting platforms. |
| `apps[].stats.installs.delta_installs` | Recent net change in active installation count. |
| `apps[].stats.ratings.average_stars` | Overall average user rating on a scale from 1 to 5. |
| `apps[].stats.released_at_ms` | Original app release timestamp in milliseconds since Unix epoch. |
| `apps[].vendor.vendor_id` | Numeric identifier string for the app's vendor. |
| `total_hits` | Total number of app listings matching the query and filter criteria. |

### Notes

- Pagination is zero-based via `page` with a `page_size` between 1 and 50 (defaults to 18).
- Leaving `query` omitted or empty returns the standard browse catalog ordered by the selected `sort` option.
- Use the returned `app_id` with [marketplace-atlassian/app](app.md) or [marketplace-atlassian/pricing](pricing.md), and `vendor.vendor_id` with [marketplace-atlassian/vendor](vendor.md).
- Data comes from Atlassian Marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketplace-atlassian/search.json`](../../../catalog/models/marketplace-atlassian/search.json) · Store page: https://www.sandbase.ai/model/marketplace-atlassian/search
