# 公拍网 auctions Search Asset Lots API: pricing, parameters and code examples

`gpai/search-asset-lots` · data API · 公拍网 auctions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auctions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gpai%2Fsearch-asset-lots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Finding lots to bid on or to monitor; the item_id it returns feeds get_asset_lot.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Fsearch-asset-lots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Fsearch-asset-lots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gpai/search-asset-lots"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gpai/search-asset-lots', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gpai/search-asset-lots", {});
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
	result, err := c.Run(ctx, "gpai/search-asset-lots", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gpai/search-asset-lots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `page` | number |  | 1-based page; use the previous call's next_page.  |
| `sort` | number |  | 1 price descending, 2 price ascending, 3 bid count descending; omit for the site default.  |
| `query` | string |  | Keyword matched against lot names, e.g. 汽车 or 房产. Chinese text as on the site.  |
| `status` | number |  | `itemStatus`: 4 即将开始, 5 进行中, 7 已成交, 8 流标, 9 撤回, 10 中止.  |
| `channel` | string |  | assets = 资产 channel (zc, channelId 43); collectibles = 珍品 channel (zp, channelId 5).  |
| `area_code` | string |  | Province code such as 320000 (江苏) or 310000 (上海). Pattern: ^[0-9]{6}$.  |
| `item_type` | number |  | Lot type code from the site's filter list (1 房产, 2 土地, 3 机械设备, 8 机动车, ...).  |
| `max_price` | number |  | Upper start-price bound in CNY.  |
| `min_price` | number |  | Lower start-price bound in CNY.  |
| `page_size` | number |  | Page size.  |
| `asset_class` | number |  | Asset class code (1 国有企业, 2 个人委托, 3 金融机构, ...).  |
| `auction_mode` | number |  | 1 在线拍, 2 同步拍, 4 直播拍, 5 一口价, 6 变卖, 7 降价拍, 8 V字拍, 9 熔断拍.  |

## Details

This API searches and browses asset and collectible auction lots from zc.gpai.net across various categories and provinces. It accepts filtering parameters such as keyword query, status, channel, asset class, price range, and sort order. It returns a paginated list of lot cards containing pricing, schedule times, bidding activity, and item identifiers.

### Use cases

- Search for specific machinery or real estate lots using Chinese keywords.
- Monitor active and upcoming auctions within a specific province code.
- Track lots within a defined starting price band to identify investment opportunities.
- Retrieve lot identifiers to fetch detailed item data using [gpai/get-asset-lot](get-asset-lot.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gpai/search-asset-lots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `area_code` | string | No | Province code such as 320000 (江苏) or 310000 (上海). Pattern: ^[0-9]{6}$. |
| `asset_class` | number | No | Asset class code (1 国有企业, 2 个人委托, 3 金融机构, ...). |
| `auction_mode` | number | No | 1 在线拍, 2 同步拍, 4 直播拍, 5 一口价, 6 变卖, 7 降价拍, 8 V字拍, 9 熔断拍. |
| `channel` | string | No | assets = 资产 channel (zc, channelId 43); collectibles = 珍品 channel (zp, channelId 5). |
| `item_type` | number | No | Lot type code from the site's filter list (1 房产, 2 土地, 3 机械设备, 8 机动车, ...). |
| `max_price` | number | No | Upper start-price bound in CNY. |
| `min_price` | number | No | Lower start-price bound in CNY. |
| `page` | number | No | 1-based page; use the previous call's next_page. |
| `page_size` | number | No | Page size. |
| `query` | string | No | Keyword matched against lot names, e.g. 汽车 or 房产. Chinese text as on the site. |
| `sort` | number | No | 1 price descending, 2 price ascending, 3 bid count descending; omit for the site default. |
| `status` | number | No | `itemStatus`: 4 即将开始, 5 进行中, 7 已成交, 8 流标, 9 撤回, 10 中止. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "channel": "assets",
  "channel_id": 43,
  "count": 20,
  "country": "CN",
  "currency": "CNY",
  "language": "zh-CN",
  "lots": [
    {
      "area_code": "500000,500100,500111",
      "area_name": "重庆",
      "asset_class": null,
      "auction_id": 332778,
      "auction_mode": 1,
      "auction_type": 1,
      "begin_time": "2026-12-28 10:00:00",
      "bid_count": 2,
      "channel_id": 43,
      "company_id": null,
      "company_name": null,
      "current_price": 4200,
      "deposit": 400,
      "deposit_type": 2,
      "end_time": "2026-12-29 10:00:00",
      "final_price": null,
      "image_url": "https://cdnimg.gpai.net/GPAI5_Compress/2026-12/60hwStn2CD9LyW1EMErg.jpg?x-oss-process=image/resize,m_lfit,h_252,w_336",
      "is_live": 0,
      "item_id": 8999681,
      "item_type": null,
      "name": "万能卧式铣床",
      "notice_id": 365161,
      "online_start_time": "2026-12-28 10:00:00",
      "onlookers": 1857,
      "start_price": 4000,
      "status": "进行中",
      "status_code": 5,
      "url": "https://zc.gpai.net/zc/detail?id=8999681"
    }
  ],
  "next_page": 2,
  "observed_at_ms": 1798474599908,
  "page": 1,
  "page_count": 250243,
  "page_size": 20
}
```

### Response fields

| Field | Meaning |
|---|---|
| `channel` | The active channel name, such as 'assets' or 'collectibles'. |
| `count` | The number of auction lots returned in the current page. |
| `lots[].item_id` | The unique numeric identifier for the auction lot, used to query lot details. |
| `lots[].name` | The title or description of the auction lot in Chinese. |
| `lots[].start_price` | The initial starting price for the auction in CNY. |
| `lots[].current_price` | The current leading bid price in CNY. |
| `lots[].bid_count` | The total number of bids submitted for the lot so far. |
| `lots[].status` | The textual auction status, such as '进行中' (in progress). |
| `lots[].begin_time` | The auction start time formatted as YYYY-MM-DD HH:mm:ss. |
| `next_page` | The page number to request in subsequent calls, or null if on the last page. |

### Notes

- Pagination is 1-based; pass the value from `next_page` into the `page` parameter for subsequent requests.
- The `area_code` parameter expects a 6-digit numeric province code string, such as '310000' for Shanghai.
- Keyword searches via the `query` parameter must be provided in Chinese text matching the website's listings.
- Use the returned `lots[].item_id` to retrieve comprehensive lot details via [gpai/get-asset-lot](get-asset-lot.md).
- Data comes from 公拍网 auctions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gpai/search-asset-lots.json`](../../../catalog/models/gpai/search-asset-lots.json) · Store page: https://www.sandbase.ai/model/gpai/search-asset-lots
