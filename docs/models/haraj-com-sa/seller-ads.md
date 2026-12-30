# Haraj Seller Ads API: pricing, parameters and code examples

`haraj-com-sa/seller-ads` · data API · Haraj · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/haraj.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=haraj-com-sa%2Fseller-ads#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Seeing everything one advertiser offers, or checking which cities they advertise in.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=haraj-com-sa%2Fseller-ads#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=haraj-com-sa%2Fseller-ads#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "haraj-com-sa/seller-ads", "seller_name": "معرض زيد العصيمي للسيارات"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('haraj-com-sa/seller-ads', {'seller_name': 'معرض زيد العصيمي للسيارات'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("haraj-com-sa/seller-ads", {
  "seller_name": "معرض زيد العصيمي للسيارات"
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
	result, err := c.Run(ctx, "haraj-com-sa/seller-ads", sandbase.Params{
		"seller_name": "معرض زيد العصيمي للسيارات",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/haraj-com-sa/seller-ads` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Profile address, e.g. https://haraj.com.sa/users/pc124664/.  |
| `page` | number |  | Page, from 1.  |
| `seller_name` | string |  | The seller's name exactly as search or listing returns it, e.g. pc124664. Give seller_name or url, not both.  |

## Details

This API retrieves all public classified ads published by a specific Haraj seller, ordered from newest renewal date first. Requests require either the exact seller name or the seller's profile URL, along with an optional page number. It includes active listings that may not appear in standard category searches, as well as the advertiser's registration date.

### Use cases

- Audit the complete inventory or active catalog of a specific merchant or dealership.
- Identify which cities and neighborhoods a targeted seller publishes advertisements in.
- Monitor ad renewal patterns by comparing published dates against updated dates.
- Check a seller's account age using their member registration timestamp.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/haraj-com-sa/seller-ads" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"seller_name": "معرض زيد العصيمي للسيارات"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page` | number | No | Page, from 1. |
| `seller_name` | string | No | The seller's name exactly as search or listing returns it, e.g. pc124664. Give seller_name or url, not both. |
| `url` | string | No | Profile address, e.g. https://haraj.com.sa/users/pc124664/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 21,
  "currency": "SAR",
  "member_since": "2025-11-02T16:28:04Z",
  "next_page": 2,
  "observed_at_ms": 1798476438649,
  "page": 1,
  "profile_url": "https://haraj.com.sa/users/%D9%85%D8%B9%D8%B1%D8%B6%20%D8%B2%D9%8A%D8%AF%20%D8%A7%D9%84%D8%B9%D8%B5%D9%8A%D9%85%D9%8A%20%D9%84%D9%84%D8%B3%D9%8A%D8%A7%D8%B1%...",
  "results": [
    {
      "car": {
        "condition": "new",
        "four_wheel_drive": null,
        "fuel": "gasoline",
        "gearbox": "auto",
        "mileage_thousand_km": null,
        "model_year": 2026,
        "offer": "sell",
        "trims": [
          "ليمتيد"
        ]
      },
      "categories": [
        "شانجان"
      ],
      "city": "مكه",
      "comment_count": 0,
      "contacts_masked": false,
      "listing_id": 195471540,
      "neighborhood": "ولي العهد",
      "photo_count": 12,
      "price_sar": 80200,
      "price_text": "80,200",
      "published_at": "2026-12-25T13:40:32Z",
      "seller_name": "معرض زيد العصيمي للسيارات",
      "text": "يعلن مــعرض زيــــــــد العـــصـــيـــمي لـلـســـــــــيــــارات\n════════\n════════ \nعن شانجان ايدو بلس ليمتد 2026 للبيع كاش او تقسيط شركتك غير معتمدة \n📍راتبك...",
      "title": "شانجان ايدو بلس ليمتد 2026 اقساط بدون دفعه اولي من 3600",
      "town": "مكه",
      "updated_at": "2026-12-28T15:55:36Z",
      "url": "https://haraj.com.sa/11195471540/"
    }
  ],
  "seller_name": "معرض زيد العصيمي للسيارات"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `member_since` | ISO 8601 UTC timestamp showing when the advertiser registered their account. |
| `count` | Total number of items returned in the current response page. |
| `next_page` | Page number for the subsequent page of listings, or null if there are no more pages. |
| `results[].listing_id` | Unique numeric identifier for the listing on Haraj. |
| `results[].price_sar` | Listing price expressed as an integer in Saudi Riyal (SAR). |
| `results[].updated_at` | ISO 8601 UTC timestamp indicating when the advertisement was last renewed or modified. |
| `results[].car.model_year` | Four-digit vehicle manufacturing year, present when the advertisement is an automobile. |
| `results[].contacts_masked` | Boolean flag indicating whether contact methods are hidden or require authentication to view. |

### Notes

- Provide either `seller_name` or `url` in the request body, but not both at the same time.
- Seller names can be obtained from prior queries using [haraj-com-sa/search](search.md) or [haraj-com-sa/listing](listing.md).
- Pagination is 1-indexed via the `page` parameter, and the presence of `next_page` indicates whether additional listings exist.
- Data comes from Haraj and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/haraj-com-sa/seller-ads.json`](../../../catalog/models/haraj-com-sa/seller-ads.json) · Store page: https://www.sandbase.ai/model/haraj-com-sa/seller-ads
