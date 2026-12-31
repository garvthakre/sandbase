# AlternativeTo Software Details API: pricing, parameters and code examples

`alternativeto/get-software` · data API · AlternativeTo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alternativeto.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=alternativeto%2Fget-software#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

After search_software or get_alternatives returned a url_name, or when the user pastes an alternativeto.net/software/...

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=alternativeto%2Fget-software#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=alternativeto%2Fget-software#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "alternativeto/get-software", "url_name": "adobe-photoshop"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('alternativeto/get-software', {'url_name': 'adobe-photoshop'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("alternativeto/get-software", {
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
	result, err := c.Run(ctx, "alternativeto/get-software", sandbase.Params{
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

Same call via the path form: `POST /v1/api/alternativeto/get-software` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url_name` | string | yes | App slug (e.g. lemmy, adobe-photoshop) or a pasted https://alternativeto.net/software/{slug}/ URL.  |

## Details

This API retrieves detailed metadata for a single software application listed on AlternativeTo, including descriptions, platform support, licensing, pricing tiers, features, and community reviews. It requires a software slug or an AlternativeTo profile URL as input.

### Use cases

- Populate internal software catalogs with licensing terms, supported operating systems, and subscription pricing ranges.
- Display community-voted feature tags and feature upvote counts for specific tools.
- Extract star ratings, app store performance metrics, and recent user reviews to assess software reputation.
- Retrieve official developer websites and app store download links for a given program.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/alternativeto/get-software" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"url_name": "adobe-photoshop"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `url_name` | string | Yes | App slug (e.g. lemmy, adobe-photoshop) or a pasted https://alternativeto.net/software/{slug}/ URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "added_date": "2009-02-27T22:07:00Z",
  "alerts": [],
  "alternatives_count": 296,
  "app_store": {
    "rating": 4.46,
    "rating_count": 96355
  },
  "app_types": [
    {
      "name": "Image Editor",
      "url_name": "image-editor"
    }
  ],
  "categories": [
    {
      "name": "Photos & Graphics",
      "url_name": "phots-and-graphics"
    }
  ],
  "comment_summary": "Adobe Photoshop is praised for its extensive features and remains a top choice for professionals in graphics and design. Many users highlight its powerful to...",
  "company": {
    "country_code": "US",
    "name": "Adobe",
    "number_of_apps": 112,
    "region": "Americas",
    "url": "https://www.adobe.com",
    "url_name": "adobe"
  },
  "creator": "Adobe",
  "creator_url": "/outgoing/software/adobe-photoshop",
  "description": "Adobe Photoshop is Adobe's professional raster graphics editor and the long-standing industry standard for photo editing, retouching, compositing, digital pa...",
  "external_links": [
    {
      "name": "Official Website",
      "type": "Official",
      "url": "/outgoing/software/adobe-photoshop"
    }
  ],
  "features": [
    {
      "category": null,
      "likes": 59,
      "name": "Color correction",
      "url_name": "color-correction"
    }
  ],
  "github": null,
  "icon_url": "https://img.alternativeto.net/icons/140/adobe-photoshop_364116.svg",
  "id": "41eec4ca-513b-4dd4-a31f-e43e0d8e5b45",
  "is_discontinued": false,
  "license": null,
  "license_cost": "Paid",
  "license_model": "Proprietary",
  "likes": 2479,
  "modified_date": "2026-12-11T14:39:00Z",
  "name": "Adobe Photoshop",
  "observed_at_ms": 1798478046455,
  "platforms": [
    {
      "name": "Windows",
      "platform_type": "desktop",
      "url_name": "windows"
    }
  ],
  "pricing": {
    "model": "Subscription",
    "one_time_max_price": 0,
    "one_time_min_price": 0,
    "subscription_max_price": 35,
    "subscription_min_price": 22,
    "subscription_period": "Monthly"
  },
  "rating": {
    "count": 65,
    "value": 3.8
  },
  "release_date": "1990-02-19T00:00:00Z",
  "review_count": 80,
  "reviews": [
    {
      "body": "Isnt open source + paid + doesnt work on Linux",
      "date": "2024-03-12T00:32:09.330Z",
      "rating": 2
    }
  ],
  "supported_languages": [
    {
      "iso_code": "en",
      "name": "English"
    }
  ],
  "tag_line": "Adobe Photoshop is the industry-standard, raster-based image editing and graphic design software developed by Adobe.",
  "tags": [
    {
      "name": "Photo Editor",
      "url_name": "photo-editor"
    }
  ],
  "url": "https://alternativeto.net/software/adobe-photoshop/about/",
  "url_name": "adobe-photoshop"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `alternatives_count` | Total count of competitor applications linked to this software listing. |
| `license_model` | Legal distribution structure of the software, such as 'Proprietary'. |
| `pricing.model` | Commercial pricing model, such as 'Subscription' or one-time payment. |
| `pricing.subscription_min_price` | Minimum recurring subscription price observed for the software. |
| `platforms[].name` | Operating system or runtime environment supported by the app, such as 'Windows' or 'Mac'. |
| `features[].likes` | Total number of user upvotes assigned to a specific capability. |
| `rating.value` | Average user rating score on a 5-point scale. |
| `reviews[].body` | Text content submitted as part of a user review. |

### Notes

- The `url_name` parameter accepts a bare application slug (such as `adobe-photoshop`) or a complete AlternativeTo software URL.
- Use [alternativeto/search-software](search-software.md) or [alternativeto/get-alternatives](get-alternatives.md) to discover valid application slugs prior to calling this endpoint.
- Fields without associated data, such as open-source licenses or `github` metadata for proprietary software, return `null`.
- Data comes from AlternativeTo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/alternativeto/get-software.json`](../../../catalog/models/alternativeto/get-software.json) · Store page: https://www.sandbase.ai/model/alternativeto/get-software
