# Atlassian Marketplace Vendor API: pricing, parameters and code examples

`marketplace-atlassian/vendor` · data API · Atlassian Marketplace · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/atlassian-marketplace.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=marketplace-atlassian%2Fvendor#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who posts an app and what else they post.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fvendor#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=marketplace-atlassian%2Fvendor#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "marketplace-atlassian/vendor", "vendor_id": "1217269"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('marketplace-atlassian/vendor', {'vendor_id': '1217269'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("marketplace-atlassian/vendor", {
  "vendor_id": "1217269"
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
	result, err := c.Run(ctx, "marketplace-atlassian/vendor", sandbase.Params{
		"vendor_id": "1217269",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/marketplace-atlassian/vendor` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Vendor URL https://marketplace.atlassian.com/vendors/{vendor_id}/{slug}; alternative to vendor_id.  |
| `app_limit` | number |  | How many of the vendor's apps to include, 0-50; default 10. Use `search` with vendor_id for the rest.  |
| `vendor_id` | string |  | Numeric vendor id, e.g. 1217269. Pattern: ^[0-9]{1,12}$.  |

## Details

Returns profile information, partner tier status, contact channels, and a list of published apps for an Atlassian Marketplace vendor. Requests require either a numeric vendor identifier or a valid Atlassian Marketplace vendor URL. An optional limit parameter controls how many of the vendor's initial applications are returned in the response payload.

### Use cases

- Verify the partner tier and support contact details for an Atlassian Marketplace vendor.
- Retrieve the total app count and initial portfolio for a specific publisher.
- Check vendor location, homepage, and trust center availability during procurement review.
- Identify a vendor's primary listings to query detailed information via complementary endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/marketplace-atlassian/vendor" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"vendor_id": "1217269"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `app_limit` | number | No | How many of the vendor's apps to include, 0-50; default 10. Use `search` with vendor_id for the rest. |
| `url` | string | No | Vendor URL https://marketplace.atlassian.com/vendors/{vendor_id}/{slug}; alternative to vendor_id. |
| `vendor_id` | string | No | Numeric vendor id, e.g. 1217269. Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": {
    "city": "Sydney",
    "country": "Australia",
    "state": "NSW"
  },
  "app_count": 439,
  "apps": [
    {
      "app_id": "1226045",
      "app_key": "appsplus-trello-jira",
      "hosting": [
        "cloud"
      ],
      "name": "Boards of Trello in Jira",
      "stats": {
        "billing_model": "linked",
        "categories": [
          "Project management"
        ],
        "cloud_fortified": "approved",
        "free_starter_tier": "enabled",
        "installs": {
          "active": 577,
          "active_per_hosting": {
            "cloud": 577,
            "data_center": 0,
            "server": 0
          },
          "bundled": false,
          "delta_installs": -7,
          "downloads": 37
        },
        "keywords": [
          "Integrations"
        ],
        "marketing_labels": [],
        "paid": true,
        "ratings": {
          "average_stars": 4.0625,
          "average_stars_per_hosting": {
            "cloud": 4.0625,
            "data_center": 0,
            "server": 0
          },
          "review_count": 8,
          "review_count_per_hosting": {
            "cloud": 8,
            "data_center": 0,
            "server": 0
          },
          "score": 2.6993140192221423
        },
        "released_at_ms": 1627461351988
      },
      "tagline": "Fast embed public Trello boards like a pro with beautiful tabs in Jira",
      "url": "https://marketplace.atlassian.com/apps/1226045",
      "vendor": {
        "name": "Apps+",
        "partner_tier": "gold",
        "url": "https://marketplace.atlassian.com/vendors/1217269",
        "vendor_id": "1217269"
      }
    }
  ],
  "contact": {
    "email": "support@appsplus.co",
    "homepage_url": "https://www.appsplus.co",
    "phone": ""
  },
  "description": "Simple apps you'll 😍 from the world's largest Atlassian app developer!",
  "enrollments": [
    {
      "program": "MARKETPLACE_PARTNER",
      "value": "GOLD"
    }
  ],
  "logo_url": "https://marketplace.atlassian.com/rest/3/developer-space/e6ff97fe-c71a-449e-a24c-2f572e8d1a88/listings/DEVELOPER_WEB/assets/ec2162c5-f904-436a-94c4-e43485776...",
  "name": "Apps+",
  "observed_at_ms": 1798477939934,
  "partner_tier": "GOLD",
  "partner_uuid": "e6ff97fe-c71a-449e-a24c-2f572e8d1a88",
  "slug": "apps",
  "source_url": "https://marketplace.atlassian.com/vendors/1217269/apps",
  "status": "ACTIVE",
  "support": {
    "email": "support@appsplus.co",
    "name": "Apps+ Support",
    "url": "https://support.appsplus.co"
  },
  "trust_center_url": null,
  "url": "https://marketplace.atlassian.com/vendors/1217269/apps",
  "vendor_id": "1217269"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `vendor_id` | The unique numeric identifier for the vendor as a string. |
| `name` | The display name of the vendor organization. |
| `partner_tier` | The Atlassian partner program tier assigned to the vendor, such as GOLD. |
| `app_count` | The total number of published apps associated with the vendor. |
| `apps[].app_id` | The numeric identifier for a specific app listing published by the vendor. |
| `apps[].stats.installs.active` | The current count of active installations across all supported hosting environments. |
| `apps[].stats.ratings.average_stars` | The average rating score of the app on a scale up to 5 stars. |
| `contact.email` | The direct business or inquiries email address for the vendor. |
| `support.url` | The external support portal or help center web address for the vendor. |
| `observed_at_ms` | The Unix epoch timestamp in milliseconds when the vendor profile record was retrieved. |

### Notes

- Accepts either `vendor_id` (1 to 12 digits) or `url` (`https://marketplace.atlassian.com/vendors/{vendor_id}/{slug}`) as the target identifier.
- The `app_limit` parameter caps the embedded `apps` array between 0 and 50 items (defaulting to 10).
- To view the full catalog of apps beyond the 50-item limit, use [marketplace-atlassian/search](search.md) filtered by the vendor's `vendor_id`.
- Individual listing details can be retrieved using [marketplace-atlassian/app](app.md) with the returned `apps[].app_id`.
- Data comes from Atlassian Marketplace and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/marketplace-atlassian/vendor.json`](../../../catalog/models/marketplace-atlassian/vendor.json) · Store page: https://www.sandbase.ai/model/marketplace-atlassian/vendor
