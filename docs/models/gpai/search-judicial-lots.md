# 公拍网 auctions Search Judicial Lots API: pricing, parameters and code examples

`gpai/search-judicial-lots` · data API · 公拍网 auctions · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/auctions.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gpai%2Fsearch-judicial-lots#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Court-ordered disposals (vehicles, property, equity).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Fsearch-judicial-lots#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gpai%2Fsearch-judicial-lots#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gpai/search-judicial-lots", "query": "汽车"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gpai/search-judicial-lots', {'query': '汽车'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gpai/search-judicial-lots", {
  "query": "汽车"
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
	result, err := c.Run(ctx, "gpai/search-judicial-lots", sandbase.Params{
		"query": "汽车",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gpai/search-judicial-lots` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string | yes | Keyword, e.g. 汽车, 房产, 股权.  |
| `start` | number |  | Offset; use the previous call's next_start.  |
| `page_size` | number |  | Page size.  |

## Details

This API performs keyword searches across Chinese judicial auction (司法拍卖) listings published on Gongpai Wang (gpai.net). It accepts a search query along with offset and page size parameters to return lot summaries including pricing, current auction status, reference values, and external lot URLs. It only returns search card metadata and does not parse individual lot detail pages.

### Use cases

- Tracking court-ordered disposals of seized vehicles and transportation equipment.
- Monitoring upcoming and ongoing judicial real estate sales in specific jurisdictions.
- Analyzing discounts between reference appraisal values and starting auction prices for distressed assets.
- Discovering equity shares or seized corporate assets scheduled for judicial liquidation.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gpai/search-judicial-lots" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"query": "汽车"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `page_size` | number | No | Page size. |
| `query` | string | Yes | Keyword, e.g. 汽车, 房产, 股权. |
| `start` | number | No | Offset; use the previous call's next_start. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "country": "CN",
  "currency": "CNY",
  "language": "zh-CN",
  "lots": [
    {
      "auction_id": null,
      "auction_time": null,
      "catalog_state": "105",
      "channel": "变卖",
      "image_url": "http://imgcdn.gpai.net/upload/courtfile/2026-7/202607231849095347.jpg",
      "item_id": 53412,
      "name": "远东汽车牌重型自卸半挂车（车牌号为：桂J6444挂）",
      "price": 11600,
      "price_label": "起拍价",
      "reference_price": 20600,
      "status": "正在进行",
      "tags": null,
      "time_desc": "预计结束：2027-1-14 10:00:00",
      "url": "https://www.gpai.net/sf/item2.do?Web_Item_ID=53412",
      "view_count": 1535
    }
  ],
  "next_start": 20,
  "observed_at_ms": 1798474602720,
  "page_size": 20,
  "query": "汽车",
  "start": 0,
  "total": 535
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total` | Total number of judicial auction lots matching the search query. |
| `next_start` | Offset value to pass into the start parameter for retrieving the next page of results. |
| `lots[].item_id` | Internal numeric identifier for the auction lot item on gpai.net. |
| `lots[].name` | Full title and description of the asset being auctioned. |
| `lots[].status` | Current progress status of the auction, such as pending (即将开始), active (正在进行), or unsold (流标). |
| `lots[].price` | Current or starting bid amount in CNY. |
| `lots[].price_label` | Label describing the price field, such as starting price (起拍价). |
| `lots[].reference_price` | Estimated assessment or market reference value of the item in CNY. |
| `lots[].time_desc` | Text description indicating the scheduled start or end time of the auction. |
| `lots[].url` | Direct URL to the full lot detail page on www.gpai.net. |

### Notes

- Pagination is offset-based: pass next_start from the response into the start parameter of your next request.
- The query parameter accepts Chinese text keywords (e.g., 汽车, 房产, 股权).
- Lot detail pages located at lots[].url are hosted on www.gpai.net and are not parsed by this endpoint.
- To search non-judicial commercial asset listings instead, use [gpai/search-asset-lots](search-asset-lots.md).
- Data comes from 公拍网 auctions and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gpai/search-judicial-lots.json`](../../../catalog/models/gpai/search-judicial-lots.json) · Store page: https://www.sandbase.ai/model/gpai/search-judicial-lots
