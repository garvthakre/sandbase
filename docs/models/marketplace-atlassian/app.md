# Atlassian Marketplace App API: pricing, parameters and code examples

`marketplace-atlassian/app` · data API · Atlassian Marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/atlassian-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketplace-atlassian%2Fapp#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Details, install counts and review counts for a known app.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fapp#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fapp#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketplace-atlassian/app", "app_id": "1210933"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketplace-atlassian/app', {'app_id': '1210933'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketplace-atlassian/app", {
  "app_id": "1210933"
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
	result, err := c.Run(ctx, "marketplace-atlassian/app", sandbase.Params{
		"app_id": "1210933",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketplace-atlassian/app` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Listing URL https://marketplace.atlassian.com/apps/{app_id}/{slug}; alternative to app_id.  |
| `app_id` | string |  | Numeric app id, e.g. 1223326 (addonId in search results). Pattern: ^[0-9]{1,12}$.  |
| `app_key` | string |  | App key, e.g. appsplus-broken-links-confluence. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,200}$.  |

## Details

This API retrieves metadata, installation metrics, and review statistics for a single Atlassian Marketplace app listing. It accepts a numeric app ID, unique app key, or full marketplace listing URL as an identifier. The returned payload combines listing details with hosting-specific usage and version records.

### Use cases

- Verify Cloud Fortified security status and supported hosting environments for a specific app.
- Track installation growth and download counts across Cloud, Data Center, and Server deployments.
- Check the latest released version and build number for each supported deployment type.
- Retrieve aggregate customer ratings, review totals, and star breakdowns by hosting type.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketplace-atlassian/app" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"app_id": "1210933"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `app_id` | string | No | Numeric app id, e.g. 1223326 (addonId in search results). Pattern: ^[0-9]{1,12}$. |
| `app_key` | string | No | App key, e.g. appsplus-broken-links-confluence. Pattern: ^[A-Za-z0-9][A-Za-z0-9._-]{0,200}$. |
| `url` | string | No | Listing URL https://marketplace.atlassian.com/apps/{app_id}/{slug}; alternative to app_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "app_id": "1210933",
  "app_key": "com.mxgraph.confluence.plugins.diagramly",
  "categories": [
    "Charts & diagramming"
  ],
  "cloud_fortified": "APPROVED",
  "created_at": "2012-07-12T20:21:14Z",
  "entity_status": "ACTIVE",
  "hosting": [
    "cloud"
  ],
  "installs": {
    "active": 58249,
    "downloads": 705862,
    "preinstalled_in_cloud": false
  },
  "latest_versions": {
    "cloud": {
      "build_number": "17001001070",
      "payment_model": "PAID_VIA_ATLASSIAN",
      "release_summary": "Minor version update",
      "released_at": "2026-12-23T13:41:43.537439376Z",
      "version": "8.1.0"
    },
    "data_center": {
      "build_number": "17002000000",
      "payment_model": "PAID_VIA_ATLASSIAN",
      "release_summary": "Updates to draw.io 33.0.8 and brings back the background color setting",
      "released_at": "2026-12-23T17:12:32.008459789Z",
      "version": "17.2.0"
    },
    "server": {
      "build_number": "1300001000",
      "payment_model": "PAID_VIA_ATLASSIAN",
      "release_summary": "Minor bug fixes and improvements",
      "released_at": "2024-09-03T13:35:58Z",
      "version": "13.0.10"
    }
  },
  "listing_status": "PUBLIC",
  "name": "draw.io Diagrams | UML, BPMN, AWS, ERD, & Flowcharts",
  "observed_at_ms": 1798477933231,
  "privacy_policy_url": "https://products.seibert.group/cloud-apps-privacy-policy?utm_source=Atlassian%20&utm_medium=marketplace&utm_campaign=draw.io_marketplace_listing",
  "product_id": "d057270f-35e2-4592-990b-7fcaa4ed37cb",
  "slug": "draw-io-diagrams-uml-bpmn-aws-erd-flowcharts",
  "source_url": "https://marketplace.atlassian.com/apps/1210933/draw-io-diagrams-uml-bpmn-aws-erd-flowcharts",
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
  "summary": "Create secure, user-friendly diagrams with the top-rated diagramming solution since 2013 and one of the first major apps on Forge.",
  "tagline": "Create secure, user-friendly diagrams with the top-rated diagramming solution since 2013 and one of the first major apps on Forge",
  "url": "https://marketplace.atlassian.com/apps/1210933/draw-io-diagrams-uml-bpmn-aws-erd-flowcharts",
  "vendor": {
    "name": "Seibert - draw.io",
    "partner_tier": "PLATINUM",
    "slug": "seibert-draw-io",
    "url": "https://marketplace.atlassian.com/vendors/1210578/seibert-draw-io",
    "vendor_id": "1210578"
  },
  "version_counts": {
    "cloud": 132,
    "data_center": 299,
    "server": 65
  },
  "watchers": 3468
}
```

### Response fields

| Field | Meaning |
|---|---|
| `app_id` | Unique numeric identifier for the marketplace listing as a string. |
| `app_key` | Reverse-DNS style unique string key for the add-on. |
| `cloud_fortified` | Atlassian Cloud Fortified program status, such as APPROVED. |
| `hosting[]` | Deployment platforms supported by the app, such as cloud, server, or data_center. |
| `latest_versions.cloud.version` | Semantic version string of the most recent release for the Cloud hosting platform. |
| `stats.installs.active_per_hosting` | Key-value map containing current active installation counts broken down by hosting platform. |
| `stats.ratings.average_stars` | Average user rating on a 1-to-5 star scale across all platforms. |
| `stats.ratings.review_count` | Total count of submitted customer reviews across all platforms. |
| `vendor.vendor_id` | Numeric identifier of the publisher, formatted as a string. |

### Notes

- You must provide at least one identifier: `app_id` (numeric string up to 12 digits), `app_key` (slug string), or `url` (canonical marketplace URL).
- Metrics such as active installs, ratings, and latest published versions are divided across individual hosting types (`cloud`, `data_center`, and `server`).
- To inspect specific user tier costs or historical release logs, call [marketplace-atlassian/pricing](pricing.md) or [marketplace-atlassian/versions](versions.md).
- Data comes from Atlassian Marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketplace-atlassian/app.json`](../../../catalog/models/marketplace-atlassian/app.json) · Store page: https://www.sandbase.ai/model/marketplace-atlassian/app
