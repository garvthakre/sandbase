# 公拍网 auctions Announcement Details API: pricing, parameters and code examples

`gpai/get-announcement` · data API · 公拍网 auctions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auctions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gpai%2Fget-announcement#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading the terms of an announced auction event.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Fget-announcement#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Fget-announcement#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gpai/get-announcement", "announcement_id": "87925"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gpai/get-announcement', {'announcement_id': '87925'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gpai/get-announcement", {
  "announcement_id": "87925"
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
	result, err := c.Run(ctx, "gpai/get-announcement", sandbase.Params{
		"announcement_id": "87925",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gpai/get-announcement` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `announcement_id` | string | yes | From list_announcements. Pattern: ^[0-9]{1,12}$.  |

## Details

This API retrieves the full details of a specific auction announcement on 公拍网 (gpai.net). It returns the announcement title, schedule, organizing auction house, asset classification, and the complete text body in both HTML and plain-text formats. It requires a single numeric announcement ID as input.

### Use cases

- Reviewing the terms, bidding conditions, and legal rules of an announced auction.
- Extracting the scheduled start and end timestamps for upcoming bidding windows.
- Identifying the auction house or managing company responsible for a given sale.
- Parsing item inventories and property specifications from announcement body text.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gpai/get-announcement" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"announcement_id": "87925"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `announcement_id` | string | Yes | From list_announcements. Pattern: ^[0-9]{1,12}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": null,
  "announcement_id": 87925,
  "api_url": "https://zc.gpai.net/api/announcement/managementDetails?announcementId=87925",
  "area_code": null,
  "area_name": null,
  "asset_class": 11,
  "asset_class_name": "公共资源",
  "auction_end_time": "2026-10-10 12:00:00",
  "auction_labels": null,
  "auction_mode": 2,
  "auction_mode_name": "网络拍卖",
  "auction_start_time": "2026-10-09 12:00:00",
  "auction_url": null,
  "company_id": 866,
  "company_name": "新疆新天地拍卖有限公司",
  "content_html": "<p style=\"text-align:center\"><span style=\"font-size:12pt\"><span style=\"font-family:Calibri\"><strong><span style=\"font-size:22.0000pt\"><span style=\"background...",
  "content_text": "拍 卖 公 告\n受委托，我公司定于2026年10月9日12时至2026年10月10日12时止(延时除外)在公拍网一资产拍卖(https：//zc.gpai.net)公开拍卖以下标的物：\n委托人所属的建（构）筑物、电子设备，其中构筑物共1项，面积324㎡，彩钢板结构；实验室工程类设备共42项，包括UPS不间断电源设...",
  "country": "CN",
  "currency": "CNY",
  "free": false,
  "item_type": 19,
  "item_type_name": "其他资产",
  "language": "zh-CN",
  "observed_at_ms": 1798474596461,
  "platform": 1,
  "publish_time": "2026-09-23 16:23:26",
  "status": "公告中",
  "status_code": 4,
  "syndicated_url": "https://auc.eastday.com/pmgg/20260923/77b0d8f54b934364833b807174015822.html",
  "title": "新疆新天地拍卖有限公司2026年10月9日各类资产拍卖公告"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `announcement_id` | Unique numeric identifier for the auction announcement. |
| `title` | Published headline of the auction announcement. |
| `publish_time` | Timestamp when the announcement was posted, in YYYY-MM-DD HH:mm:ss format. |
| `auction_start_time` | Scheduled start time for bidding, in YYYY-MM-DD HH:mm:ss format. |
| `auction_end_time` | Scheduled end time for bidding, in YYYY-MM-DD HH:mm:ss format. |
| `company_name` | Name of the auction house or organization hosting the event. |
| `content_html` | Full announcement text formatted with original HTML markup. |
| `content_text` | Full announcement body extracted as unformatted plain text. |
| `asset_class_name` | Category name of the asset group being auctioned, such as public resources. |
| `status` | Current publication status label of the announcement. |

### Notes

- The `announcement_id` parameter must be a numeric string containing between 1 and 12 digits.
- Valid announcement identifiers can be obtained by querying [gpai/list-announcements](list-announcements.md).
- Time values (`publish_time`, `auction_start_time`, `auction_end_time`) are returned in local time formatted as `YYYY-MM-DD HH:mm:ss`.
- Data comes from 公拍网 auctions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gpai/get-announcement.json`](../../../catalog/models/gpai/get-announcement.json) · Store page: https://www.sandbase.ai/model/gpai/get-announcement
