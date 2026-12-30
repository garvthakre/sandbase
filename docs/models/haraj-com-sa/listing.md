# Haraj Listing API: pricing, parameters and code examples

`haraj-com-sa/listing` · data API · Haraj · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/haraj.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=haraj-com-sa%2Flisting#inspect)

**Price:** variable (reference: $0.004) · **Modes:** sync

Checking one ad found with search or pasted as a haraj.com.sa link: is it still up, what does the seller ask, and what have buyers offered in the comments.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.004)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=haraj-com-sa%2Flisting#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=haraj-com-sa%2Flisting#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "haraj-com-sa/listing", "listing_id": 117054798}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('haraj-com-sa/listing', {'listing_id': 117054798})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("haraj-com-sa/listing", {
  "listing_id": 117054798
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
	result, err := c.Run(ctx, "haraj-com-sa/listing", sandbase.Params{
		"listing_id": 117054798,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/haraj-com-sa/listing` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | The ad's address, e.g. https://haraj.com.sa/11195474181/. Give url or listing_id, not both.  |
| `listing_id` | number |  | The id search returns, e.g. 195474181, without the 11 in front of it in the address.  |

## Details

The Haraj Listing API retrieves full details for a single Haraj listing using either its listing ID or page URL. It returns the ad's title, descriptive text, pricing, location, seller information, media, vehicle attributes, and public comment threads. Listings that return data are currently published, while removed or expired ads return a not found response.

### Use cases

- Verify whether a specific listing found in search results remains active.
- Monitor buyer bids and seller replies within an ad's public comment section.
- Extract listing prices, descriptions, and photo URLs for marketplace cataloging.
- Inspect vehicle specifications and neighborhood-level location details for specific listings.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/haraj-com-sa/listing" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"listing_id": 117054798}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `listing_id` | number | No | The id search returns, e.g. 195474181, without the 11 in front of it in the address. |
| `url` | string | No | The ad's address, e.g. https://haraj.com.sa/11195474181/. Give url or listing_id, not both. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "car": null,
  "categories": [
    "كل الحراج"
  ],
  "city": "نجران",
  "comment_count": 5,
  "comments": [
    {
      "by_seller": false,
      "commenter": 1,
      "number": 2,
      "posted_at": "2025-07-23T00:01:00Z",
      "private": false,
      "reply_to": null,
      "text": "سلام وين مكتب"
    }
  ],
  "comments_open": true,
  "contacts_masked": false,
  "currency": "SAR",
  "listing_id": 117054798,
  "neighborhood": "العريسة",
  "observed_at_ms": 1798476436733,
  "photos": [
    "https://img4cdn.haraj.com.sa/userfiles30/2026-12-03/900x754-1_-GO__MTc5NjI4NTI0MTA1MzExMTA2NzU2.jpg"
  ],
  "price_sar": null,
  "price_text": null,
  "published_at": "2023-06-14T14:35:58Z",
  "seller_name": "عالم الأرقام للخدمات العامة",
  "text": "‏العقد الإلكتروني من وزارة العدل\n‏اختصار للوقت وانجاز سريع وتقنية\n‏وخطوة رائعة\n‏للراغبين في عقد الزواج من السعوديين وغيرهم من المقيمين\n‏وتعبئة البيانات\n‏بسهو...",
  "title": "عقد الزواج الالكتروني",
  "town": "نجران",
  "updated_at": "2026-12-27T13:55:54Z",
  "url": "https://haraj.com.sa/11117054798/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `listing_id` | The numeric identifier for the Haraj listing without the leading URL prefix. |
| `title` | The title of the advertisement as posted by the seller. |
| `price_sar` | The explicit asking price in Saudi Riyals (SAR), or null if unstated. |
| `city` | The name of the Saudi Arabian city where the listing is located. |
| `comments[].text` | The text content of a comment, often containing buyer bids or questions. |
| `comments[].by_seller` | A boolean indicating whether the comment was posted by the listing author. |
| `photos[]` | A direct URL to a photo uploaded for the listing. |
| `published_at` | The initial publication timestamp in ISO 8601 format. |
| `car` | An object containing vehicle-specific metadata, or null for non-vehicle listings. |

### Notes

- Provide either `listing_id` or `url` in the request, but do not supply both.
- When providing `listing_id`, omit the leading '11' that appears in the standard URL address.
- Phone numbers are not returned in the response, even if contacts are unmasked.
- To discover listing IDs or search by category, use [haraj-com-sa/search](search.md), or view a user's other posts with [haraj-com-sa/seller-ads](seller-ads.md).
- Data comes from Haraj and is returned as the source publishes it.

### Pricing

$0.004 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/haraj-com-sa/listing.json`](../../../catalog/models/haraj-com-sa/listing.json) · Store page: https://www.sandbase.ai/model/haraj-com-sa/listing
