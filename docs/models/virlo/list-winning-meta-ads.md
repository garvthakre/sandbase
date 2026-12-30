# Virlo List Winning Meta Ads API: pricing, parameters and code examples

`virlo/list-winning-meta-ads` · data API · Virlo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/virlo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=virlo%2Flist-winning-meta-ads#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Which paid short-form creatives are currently running longest on Meta, with the Ad Library link to inspect them.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-winning-meta-ads#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=virlo%2Flist-winning-meta-ads#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "virlo/list-winning-meta-ads"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('virlo/list-winning-meta-ads', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("virlo/list-winning-meta-ads", {});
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
	result, err := c.Run(ctx, "virlo/list-winning-meta-ads", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/virlo/list-winning-meta-ads` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum ads to return (1-100), in Virlo's order.  |

## Details

Returns active Meta ad creatives that launched within the last 90 days across Facebook and Instagram. Each record includes ad copy, run dates, Meta Ad Library links, advertiser profile details, and direct video media URLs. The endpoint accepts an optional limit parameter to restrict the number of returned ads.

### Use cases

- Identify high-performing ad creatives that have sustained active spend over an extended duration.
- Extract top direct-response ad copy, captions, and call-to-action button types across industries.
- Download active Meta video creatives using signed media URLs for creative analysis and benchmarking.
- Navigate directly to the Meta Ad Library via archive IDs to inspect advertiser details and targeting disclosures.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/virlo/list-winning-meta-ads" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `limit` | number | No | Maximum ads to return (1-100), in Virlo's order. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "ads": [
    {
      "ad_archive_id": "2313853862720840",
      "body": "Help me pay back my student loans with balloons for brands. Hope Booking.com liked theirs 🧳🎈",
      "caption": "www.booking.com",
      "created_at": "2026-10-09T02:35:13.776619+00:00",
      "cta_type": "BOOK_TRAVEL",
      "days_running": 90,
      "end_date": "2026-10-08",
      "id": "b69d58ca-b196-456f-9dd6-12aa7745874c",
      "is_active": true,
      "page_id": "131840030178250",
      "page_like_count": 17658944,
      "page_profile_picture_url": "https://scontent-iad3-2.xx.fbcdn.net/v/t39.35426-6/746463854_919626837827505_1699452283597576143_n.jpg?stp=dst-jpg_s60x60_tt6&_nc_cat=103&ccb=1-7&_nc_sid=c53...",
      "page_profile_url": "https://www.facebook.com/bookingcom/",
      "start_date": "2026-09-28",
      "title": "",
      "url": "https://www.facebook.com/ads/library/?id=2313853862720840",
      "video_url": "https://video-iad3-1.xx.fbcdn.net/o1/v/t2/f2/m367/AQPGetQZx-oOzy_8RPaIVMacPMV6yn3cuYjWzRrrMnKKQXXUWfSciAM3OC5fC0IR5n0fXolARq-RAl9LlLLXI-LBlk0t7Ov_ZpXF2R8TUA...."
    }
  ],
  "count": 20,
  "meta": {
    "count": 60,
    "is_fallback": false,
    "updated_at": "2026-12-27T16:08:03.558Z",
    "window_used": "active, started in last 90 days"
  },
  "observed_at_ms": 1798437076547,
  "source_url": "https://virlo.ai/api/data/meta-ads",
  "total": 60
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ads[].ad_archive_id` | Unique identifier assigned to the ad in the Meta Ad Library. |
| `ads[].body` | Primary text copy displayed alongside the ad creative. |
| `ads[].caption` | Destination domain or display caption shown beneath the creative. |
| `ads[].cta_type` | Call-to-action button identifier, such as BOOK_TRAVEL or SHOP_NOW. |
| `ads[].days_running` | Number of days the ad has remained active since its start date. |
| `ads[].url` | Direct URL to view the ad within the public Meta Ad Library. |
| `ads[].video_url` | Temporary signed CDN URL for downloading or playing the ad's video file. |
| `ads[].page_like_count` | Total number of likes on the advertiser's associated Facebook page. |
| `meta.window_used` | Description of the filtering window applied to the dataset, such as active ads started in the last 90 days. |

### Notes

- The `limit` parameter accepts an integer between 1 and 100 to cap the number of returned results.
- Video URLs in `ads[].video_url` are signed CDN links that expire over time.
- Combine with [virlo/list-viral-hooks](list-viral-hooks.md) to compare paid Meta ad creatives against organic short-form video hooks.
- Data comes from Virlo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/virlo/list-winning-meta-ads.json`](../../../catalog/models/virlo/list-winning-meta-ads.json) · Store page: https://www.sandbase.ai/model/virlo/list-winning-meta-ads
