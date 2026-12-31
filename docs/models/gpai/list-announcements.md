# 公拍网 auctions Announcement Directory API: pricing, parameters and code examples

`gpai/list-announcements` · data API · 公拍网 auctions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auctions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gpai%2Flist-announcements#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Upcoming auction events across houses; the announcement_id feeds get_announcement.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Flist-announcements#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Flist-announcements#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gpai/list-announcements"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gpai/list-announcements', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gpai/list-announcements", {});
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
	result, err := c.Run(ctx, "gpai/list-announcements", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gpai/list-announcements` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | Page.  |
| `query` | string |  | Keyword matched against announcement titles.  |
| `item_type` | number |  | Item type.  |
| `page_size` | number |  | Page size.  |
| `asset_class` | number |  | Asset class.  |
| `auction_mode` | number |  | Auction mode.  |

## Details

This API retrieves auction announcements published by auction houses on 公拍网, ordered with the newest first. It supports optional filtering by search query keywords, item type, auction mode, asset class, and pagination parameters. The resulting announcements provide high-level scheduling, publishing house details, and announcement identifiers.

### Use cases

- Discover upcoming auction events across multiple auction houses in China.
- Monitor newly published vehicle or real estate auction announcements matching specific keywords.
- Filter auction notices by category to track specific types such as rental rights or commercial property.
- Retrieve announcement identifiers to fetch full event disclosures via related detail endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gpai/list-announcements" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `asset_class` | number | No | Asset class. |
| `auction_mode` | number | No | Auction mode. |
| `item_type` | number | No | Item type. |
| `page` | number | No | Page. |
| `page_size` | number | No | Page size. |
| `query` | string | No | Keyword matched against announcement titles. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "announcements": [
    {
      "address": null,
      "announcement_id": 100735,
      "api_url": "https://zc.gpai.net/api/announcement/managementDetails?announcementId=100735",
      "area_code": null,
      "asset_class": 1,
      "auction_end_time": "2027-01-12 17:30:00",
      "auction_labels": null,
      "auction_mode": 2,
      "auction_start_time": "2026-12-28 17:30:00",
      "auction_url": null,
      "company_id": 10316,
      "company_name": "红河州昌旺拍卖有限公司",
      "free": false,
      "item_type": 7,
      "item_type_name": "租赁权",
      "platform": 1,
      "publish_time": "2026-12-28 17:19:08",
      "status": "公告中",
      "status_code": 4,
      "syndicated_url": "https://auc.eastday.com/pmgg/20261228/712ab8d624f94186a70a02e8d6cfd343.html",
      "title": "蒙自市文萃路136号蒙自市广播电视局办公楼（蒙自融媒发展集团有限责任公司文萃路136号融媒集团办公楼）租赁权竞拍公告"
    }
  ],
  "count": 20,
  "country": "CN",
  "currency": "CNY",
  "language": "zh-CN",
  "next_page": 2,
  "observed_at_ms": 1798474596104,
  "page": 1,
  "page_count": 16200,
  "page_size": 20,
  "query": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcements[].announcement_id` | The unique numeric identifier for the auction announcement, used to retrieve full announcement details. |
| `announcements[].title` | The full headline or title of the auction announcement. |
| `announcements[].company_name` | The legal name of the auction house or agency hosting the auction event. |
| `announcements[].auction_start_time` | The scheduled start date and time of the auction in 'YYYY-MM-DD HH:MM:SS' format. |
| `announcements[].auction_end_time` | The scheduled closing date and time of the auction in 'YYYY-MM-DD HH:MM:SS' format. |
| `announcements[].item_type_name` | The descriptive category of the lot being auctioned, such as '机动车' (motor vehicle) or '房产' (real estate). |
| `announcements[].status` | The current publication status string of the announcement, such as '公告中' (announcing). |
| `announcements[].syndicated_url` | The direct external URL to the public web announcement page. |
| `page` | The current page number returned in the response. |
| `page_count` | The total number of available result pages based on the current page size. |

### Notes

- Pagination is controlled using the numeric 'page' and 'page_size' parameters, with the response providing 'next_page' and 'page_count'.
- Filtering fields like 'asset_class', 'auction_mode', and 'item_type' accept numeric code identifiers.
- Use the returned 'announcement_id' with [gpai/get-announcement](get-announcement.md) to fetch the full announcement terms and associated lot lists.
- Data comes from 公拍网 auctions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gpai/list-announcements.json`](../../../catalog/models/gpai/list-announcements.json) · Store page: https://www.sandbase.ai/model/gpai/list-announcements
