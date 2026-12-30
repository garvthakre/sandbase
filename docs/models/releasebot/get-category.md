# Releasebot Software Release Notes Get Category API: pricing, parameters and code examples

`releasebot/get-category` · data API · Releasebot Software Release Notes · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/releasebot-software-release-notes.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=releasebot%2Fget-category#inspect)

**Price:** variable (reference: $0.002) · **Modes:** sync

Getting recent release notes and tracked products for a specific software category such as ai-coding-assistants or browsers.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.002)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=releasebot%2Fget-category#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=releasebot%2Fget-category#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "releasebot/get-category", "slug": "accounting-and-erp"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('releasebot/get-category', {'slug': 'accounting-and-erp'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("releasebot/get-category", {
  "slug": "accounting-and-erp"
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
	result, err := c.Run(ctx, "releasebot/get-category", sandbase.Params{
		"slug": "accounting-and-erp",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/releasebot/get-category` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `slug` | string | yes | Category slug (e.g. ai-coding-assistants) or full URL.  |
| `limit` | number |  | Maximum number of releases to return (default 10).  |

## Details

This API returns metadata, tracked software products, and recent release notes for a specified software category. It accepts a category slug or full category URL, along with an optional limit parameter to control the number of releases returned.

### Use cases

- Tracking new feature updates across all monitored tools in a specific market segment.
- Displaying recent changelogs for a specific software vertical in an internal dashboard.
- Auditing the full list of products and vendors tracked within a given software category.
- Aggregating vendor release notes to spot industry-wide update patterns and regulatory changes.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/releasebot/get-category" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"slug": "accounting-and-erp"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum number of releases to return (default 10). |
| `slug` | string | Yes | Category slug (e.g. ai-coding-assistants) or full URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "description": "Updates for accounting, enterprise resource planning, procurement, and spend management software.",
  "name": "Accounting and ERP",
  "products": [
    {
      "name": "Coupa",
      "slug": "coupa",
      "source_url": "https://compass.coupa.com/en-us/products/release-notes",
      "vendor_name": "Coupa",
      "vendor_slug": "coupa"
    }
  ],
  "releases": [
    {
      "product_name": "Quickbooks",
      "release_date": "2026-12-11T06:29:01.191092+00:00",
      "slug": "2026-year-end-updates-for-accountants-38203",
      "source_url": "https://www.firmofthefuture.com/product-update/december-2026-mpu/",
      "summary": "Quickbooks releases a broad slate of accountant-focused updates, including AI-powered Intuit Accountant Suite tools, faster month-end close workflows, enhanc...",
      "title": "2026 Year-End Updates for Accountants",
      "vendor_name": "Intuit",
      "version": null
    }
  ],
  "slug": "accounting-and-erp",
  "url": "https://releasebot.io/updates/categories/accounting-and-erp"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | The name of the software category. |
| `description` | A summary of the software types and workflows grouped within this category. |
| `products[].name` | The name of a tracked product assigned to this category. |
| `products[].source_url` | The external URL where the product's official release notes are published. |
| `products[].vendor_name` | The company or vendor that owns the product. |
| `releases[].product_name` | The name of the product that issued the release. |
| `releases[].release_date` | The publication date and time of the release note in ISO 8601 format. |
| `releases[].title` | The title or headline of the release note. |
| `releases[].summary` | A plain text summary of the features and updates included in the release. |
| `releases[].version` | The version tag or number associated with the release, or null if not provided. |

### Notes

- The `slug` parameter accepts either an individual slug identifier (such as `accounting-and-erp`) or a full Releasebot category URL.
- The `limit` parameter controls the maximum number of release entries returned and defaults to 10 if omitted.
- To discover available categories and their slugs, use [releasebot/list-categories](list-categories.md).
- Data comes from Releasebot Software Release Notes and is returned as the source publishes it.

### Pricing

$0.002 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/releasebot/get-category.json`](../../../catalog/models/releasebot/get-category.json) · Store page: https://www.sandbase.ai/model/releasebot/get-category
