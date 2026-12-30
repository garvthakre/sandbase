# Affiliate.com Merchants Search API: pricing, parameters and code examples

`affiliate/merchants-search` · data API · Affiliate.com · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/affiliate-com.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=affiliate%2Fmerchants-search#inspect)

**Price:** variable (reference: $0.05) · **Modes:** sync

Find retailers and brands across affiliate networks by name or domain, and see which network carries them, how many products they list, their categories and countries, and link templates to fill with your own publisher…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.05)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fmerchants-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=affiliate%2Fmerchants-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "affiliate/merchants-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('affiliate/merchants-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("affiliate/merchants-search", {});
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
	result, err := c.Run(ctx, "affiliate/merchants-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/affiliate/merchants-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page number, starting at 1.  |
| `fields` | string |  | Comma-separated merchant record fields to keep, for example `name,home_url,network,countries`. Omit for every field. Only names of returned fields work here: `countries_market` and `countries_origin` are filters, not…  |
| `search` | string |  | Case-insensitive fragment of the merchant name or home_url, for example `Walmart` or `walmart.com`. Does not match IDs.  |
| `per_page` | number |  | Merchants per page, 1 to 50. Defaults to 10 here; merchant records are large.  |
| `countries` | string |  | Comma-separated ISO 3166-1 alpha-2 codes the merchant operates in, for example `US,CA`.  |
| `currencies` | string |  | Comma-separated ISO 4217 codes.  |
| `origin_ids` | string |  | Comma-separated merchant IDs as the source network assigns them.  |
| `network_ids` | string |  | Comma-separated numeric network IDs, as in a merchant's `network.id`.  |
| `category_ids` | string |  | Comma-separated `cat_` category IDs.  |
| `canonical_ids` | string |  | Comma-separated canonical `mer_` merchant IDs.  |
| `category_name` | string |  | Category name filter.  |
| `feed_languages` | string |  | Comma-separated ISO 639-1 codes of the product feed.  |
| `merchant_types` | string |  | Comma-separated: `standard`, `asn` (Amazon Seller Network).  |
| `countries_market` | string |  | Comma-separated codes for the merchant's market countries.  |
| `countries_origin` | string |  | Comma-separated codes for the merchant's origin country.  |
| `product_count_max` | number |  | Only merchants with at most this many products.  |
| `product_count_min` | number |  | Only merchants with at least this many products.  |
| `promotion_count_max` | number |  | Only merchants with at most this many promotions.  |
| `promotion_count_min` | number |  | Only merchants with at least this many promotions.  |
| `has_commissionable_url` | number |  | `1` keeps only merchants with a stored commissionable URL template. Not a test for linkability: read providers[].template instead.  |

## Details

The Affiliate.com Merchants Search API searches and filters affiliate retailers across multiple networks using criteria such as name, domain, network IDs, categories, and country codes. It returns paginated results containing extended merchant profiles, including associated affiliate networks, canonical identifiers, supported features, and link templates. Requests accept optional filtering, pagination, and field-selection query parameters.

### Use cases

- Identify which affiliate networks manage a specific brand or retailer domain.
- Retrieve affiliate tracking URL templates to format links with custom publisher and sub-affiliate IDs.
- Filter active merchants operating in specific countries or dealing in specific currencies.
- Find retailers with large active product catalogs by filtering on minimum product counts.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/affiliate/merchants-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `search` | string | No | Case-insensitive fragment of the merchant name or home_url, for example `Walmart` or `walmart.com`. Does not match IDs. |
| `network_ids` | string | No | Comma-separated numeric network IDs, as in a merchant's `network.id`. |
| `origin_ids` | string | No | Comma-separated merchant IDs as the source network assigns them. |
| `canonical_ids` | string | No | Comma-separated canonical `mer_` merchant IDs. |
| `category_ids` | string | No | Comma-separated `cat_` category IDs. |
| `category_name` | string | No | Category name filter. |
| `countries` | string | No | Comma-separated ISO 3166-1 alpha-2 codes the merchant operates in, for example `US,CA`. |
| `countries_origin` | string | No | Comma-separated codes for the merchant's origin country. |
| `countries_market` | string | No | Comma-separated codes for the merchant's market countries. |
| `currencies` | string | No | Comma-separated ISO 4217 codes. |
| `feed_languages` | string | No | Comma-separated ISO 639-1 codes of the product feed. |
| `merchant_types` | string | No | Comma-separated: `standard`, `asn` (Amazon Seller Network). |
| `product_count_min` | number | No | Only merchants with at least this many products. |
| `product_count_max` | number | No | Only merchants with at most this many products. |
| `promotion_count_min` | number | No | Only merchants with at least this many promotions. |
| `promotion_count_max` | number | No | Only merchants with at most this many promotions. |
| `has_commissionable_url` | number | No | `1` keeps only merchants with a stored commissionable URL template. Not a test for linkability: read providers[].template instead. |
| `per_page` | number | No | Merchants per page, 1 to 50. Defaults to 10 here; merchant records are large. |
| `page` | number | No | Page number, starting at 1. |
| `fields` | string | No | Comma-separated merchant record fields to keep, for example `name,home_url,network,countries`. Omit for every field. Only names of returned fields work here: `countries_market` and `countries_origin` are filters, not fields, so ask for `countries` and keep the filter as its own option. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "data": [
    {
      "brand_count": 0,
      "canonical": null,
      "categories": [],
      "cookie_duration": null,
      "countries": [
        "US"
      ],
      "countries_origin": [
        "US"
      ],
      "currencies": [
        "USD"
      ],
      "description": "Cuddleux is a home textile brand specializing in plush faux fur blankets that combine comfort, texture, and everyday style. Our collection features versatile...",
      "domains": [
        "https://www.amazon.com"
      ],
      "feed_languages": [],
      "home_url": null,
      "icon_url": "https://placehold.co/112x32/EBF4FF/7F9CF56?text=%09Cuddleux+US",
      "id": 939726,
      "logo_url": "https://placehold.co/112x32/EBF4FF/7F9CF56?text=%09Cuddleux+US",
      "name": "\tCuddleux US",
      "network": {
        "canonical_id": "net_01kkgbymyxfw6wg9yr9d9ywfw3",
        "icon_url": "https://img.affiliate.com/logos/groups/92/64x64.png",
        "id": 9200,
        "links": {
          "canonical": "https://api.affiliate.com/v1/networks/net_01kkgbymyxfw6wg9yr9d9ywfw3?extended=1",
          "self": "https://api.affiliate.com/v1/networks/rnet_01kkgbytebeqggqqd33sjn6dxe?extended=1"
        },
        "logo_url": "https://img.affiliate.com/logos/groups/92/64x64.png",
        "name": "Levanta",
        "region": "US",
        "slug": "rnet_3sjn6dxe",
        "url": "https://levanta.io"
      },
      "object_id": "nmer_01kzcz611x7q2q1h93bq5wm01a",
      "origin_id": "b3d9f41b-15ba-42ea-ac61-b784797915fb",
      "origin_name": null,
      "product_count": 10,
      "providers": [
        {
          "approval": null,
          "deeplink": null,
          "outclick": null,
          "provider": "network",
          "status": null,
          "status_changed_at": null,
          "supports_deeplinking": null,
          "template": null,
          "url": null
        }
      ],
      "slug": "nmer_bq5wm01a",
      "supports": {
        "products": true,
        "promotions": false,
        "services": false
      },
      "supports_deeplinking": null
    }
  ],
  "meta": {
    "current_page": 1,
    "fields": [
      "id"
    ],
    "from": 1,
    "last_page": 2336,
    "per_page": 10,
    "to": 10,
    "total": 23351
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `data[].id` | Unique integer identifier assigned to the merchant record. |
| `data[].name` | Display name of the merchant or brand. |
| `data[].canonical.id` | Universal canonical merchant identifier prefixed with `mer_` used to link the same brand across different networks. |
| `data[].network.name` | Name of the affiliate network hosting the merchant. |
| `data[].product_count` | Total count of active products available in the merchant's catalog. |
| `data[].countries` | Array of two-letter ISO 3166-1 alpha-2 country codes where the merchant operates. |
| `data[].providers[].template` | Redirect URL template string containing placeholder tokens like `{AFF_ID}` and `{SUB_ID}` for inserting publisher identifiers. |
| `data[].supports.products` | Boolean indicating whether product-level data feeds are supported for this merchant. |
| `meta.total` | Total number of merchant records matching the query parameters across all pages. |

### Notes

- Results are paginated with `per_page` supporting values from 1 to 50 (defaults to 10), tracked alongside page progress in `meta`.
- Comma-separated query parameters (such as `countries`, `network_ids`, and `currencies`) must follow their respective ISO standards or vendor ID formats.
- To retrieve individual merchant records directly without querying search filters, refer to the [affiliate/merchants-get](merchants-get.md) endpoint.
- Data comes from Affiliate.com and is returned as the source publishes it.

### Pricing

$0.05 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/affiliate/merchants-search.json`](../../../catalog/models/affiliate/merchants-search.json) · Store page: https://www.sandbase.ai/model/affiliate/merchants-search
