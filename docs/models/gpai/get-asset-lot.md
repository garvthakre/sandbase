# 公拍网 auctions Asset Lot Details API: pricing, parameters and code examples

`gpai/get-asset-lot` · data API · 公拍网 auctions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auctions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gpai%2Fget-asset-lot#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Reading the full terms and current state of a lot found with search_asset_lots or pasted as a zc/detail URL.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Fget-asset-lot#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Fget-asset-lot#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gpai/get-asset-lot", "item_id": "8999681"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gpai/get-asset-lot', {'item_id': '8999681'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gpai/get-asset-lot", {
  "item_id": "8999681"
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
	result, err := c.Run(ctx, "gpai/get-asset-lot", sandbase.Params{
		"item_id": "8999681",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gpai/get-asset-lot` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | A pasted https://zc.gpai.net/zc/detail?id=<item_id> or /zp/detail URL instead of item_id.  |
| `item_id` | string |  | zc lot id, e.g. 8629164 (from search_asset_lots). Pattern: ^[0-9]{1,12}$.  |

## Details

Retrieves comprehensive details for a specific asset auction lot on zc.gpai.net, including financial terms, legal notices, auctioneer metadata, and current bidding status. The endpoint accepts either a numeric item ID or a direct lot detail URL.

### Use cases

- Verify auction terms, required deposits, and commission rates prior to bidding.
- Monitor live auction progress, including current prices, participant counts, and the latest bid records.
- Extract legal agreement documents and special condition notices associated with an asset.
- Retrieve asset technical specifications, item location, and reference imagery.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gpai/get-asset-lot" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"item_id": "8999681"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `item_id` | string | No | zc lot id, e.g. 8629164 (from search_asset_lots). Pattern: ^[0-9]{1,12}$. |
| `url` | string | No | A pasted https://zc.gpai.net/zc/detail?id=<item_id> or /zp/detail URL instead of item_id. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "address": "重庆重庆市大足区双桥厂区",
  "area_code": "500000,500100,500111",
  "area_name": "重庆",
  "asset_class": 1,
  "auction_id": 332778,
  "auction_mode": 1,
  "auction_mode_label": "在线拍",
  "auction_period": 24,
  "auction_type": 1,
  "auction_url": "https://zc.gpai.net/zc/specialAuctionDetail?meetId=332778",
  "begin_time": "2026-12-28 10:00:00",
  "bid_count": 0,
  "bid_increment": 200,
  "bidding_agreement_html": "<p style=\"text-align:left\"><span style=\"font-size:12pt\"><span style=\"background-color:#ffffff\"><span style=\"font-family:Calibri\"><span style=\"font-size:12.00...",
  "bids": {
    "current_price": 4200,
    "delayed_time_s": null,
    "end_time": "2026-12-29 10:00:00",
    "next_price": 4400,
    "records": [
      {
        "bid_id": 24624935,
        "bid_way": "网络出价",
        "bid_way_code": 1,
        "paddle": "H5481",
        "price": 4200,
        "status": "领先",
        "time": "2026-12-28 16:39:13"
      }
    ],
    "server_time": "2026-12-29 01:06:29",
    "start_price": null,
    "start_time": null,
    "status": "进行中",
    "status_code": 5,
    "total_records": 2
  },
  "channel": "assets",
  "channel_id": 43,
  "clinch_condition": "至少1人报名",
  "commission_type": 1,
  "commission_value": 2.85,
  "company": {
    "address": "灵石路699号6号楼1楼101室",
    "company_id": 192,
    "followers": 347,
    "logo_url": "http://cdnimg.gpai.net/GPAI5/20191218024311-011-KTZQ.jpg?x-oss-process=image/resize,p_100",
    "name": "上海景诚拍卖有限公司",
    "profile_html": "<p>上海景诚拍卖有限公司经上海市经委批准，成立于2004年4月。经营范围：各类商品拍卖，物业管理，房地产经纪，招投标代理。</p>\n\n<p>景诚拍卖由上汽集团下属上海汽车资产经营有限公司投资组建，上海汽车资产经营有限公司是世界500强企业上海汽车集团股份有限公司的全资子公司，注册资本人民币8.18亿元，负责上汽...",
    "service_tags": "1,2,3,4,5,6,9",
    "url": "https://zc.gpai.net/zc/mechanismDivision?id=192"
  },
  "country": "CN",
  "created_at": "2026-12-14T04:19:50.000+0000",
  "currency": "CNY",
  "current_price": 4200,
  "delayed_time_s": 300,
  "deposit": 400,
  "deposit_type": 2,
  "description_html": "设备编号：2067014；规格型号：X62W；生产厂家：北京一机床厂；",
  "end_time": "2026-12-29 10:00:00",
  "final_price": null,
  "has_priority_bidder": false,
  "images": [
    "https://cdnimg.gpai.net/GPAI5_Compress/2026-12/60hwStn2CD9LyW1EMErg.jpg"
  ],
  "is_live": 0,
  "item_id": 8999681,
  "item_type": 3,
  "language": "zh-CN",
  "markup_type": 1,
  "name": "万能卧式铣床",
  "notice_html": "<p style=\"text-align:center\"><span style=\"font-size:12pt\"><span style=\"background-color:#ffffff\"><span style=\"font-family:Calibri\"><strong><span style=\"font-..."
}
```

### Response fields

| Field | Meaning |
|---|---|
| `item_id` | Unique numeric identifier for the asset lot. |
| `start_price` | Opening bid price for the lot in the designated currency. |
| `bid_increment` | Minimum price increase required for each subsequent bid in CNY. |
| `bids.current_price` | Highest bid recorded at the time of the query. |
| `bids.records[].price` | Amount offered in a specific bid entry. |
| `bids.records[].status` | Status of the bid entry indicating whether it is leading or outbid. |
| `company.name` | Full legal name of the auction house managing the lot. |
| `images[]` | Direct URLs to hosted photographs of the auction item. |
| `notice_html` | HTML-formatted text containing the official bidding notice and legal rules. |
| `deposit` | Required security deposit amount in CNY necessary to participate in the auction. |

### Notes

- Requests accept either a numeric `item_id` (up to 12 digits) or a valid lot URL passed to `url`.
- Item IDs can be retrieved beforehand using [gpai/search-asset-lots](search-asset-lots.md).
- The `bids.records` array contains only the most recent page of bidding transactions rather than the full historical log.
- Data comes from 公拍网 auctions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gpai/get-asset-lot.json`](../../../catalog/models/gpai/get-asset-lot.json) · Store page: https://www.sandbase.ai/model/gpai/get-asset-lot
