# Cninfo Get Company Profile API: pricing, parameters and code examples

`cninfo-com-cn/get-company-profile` · data API · Cninfo · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cninfo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=cninfo-com-cn%2Fget-company-profile#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Point-in-time issuer research: who the company is, what it does, who runs it and what it paid out.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fget-company-profile#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=cninfo-com-cn%2Fget-company-profile#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "cninfo-com-cn/get-company-profile", "stock_code": "600519"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('cninfo-com-cn/get-company-profile', {'stock_code': '600519'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("cninfo-com-cn/get-company-profile", {
  "stock_code": "600519"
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
	result, err := c.Run(ctx, "cninfo-com-cn/get-company-profile", sandbase.Params{
		"stock_code": "600519",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/cninfo-com-cn/get-company-profile` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `stock_code` | string | yes | Security code as cninfo uses it: 6-digit A share (600519, 000001, 300750) or 5-digit Hong Kong code (00700). Pattern: ^[0-9A-Za-z]{4,8}$.  |

## Details

Returns profile details, basic financial and share metrics, executive listings, and dividend history for Chinese A-share issuers. It takes a single security code as input. The data includes registration details, business scope, listing metadata, and key balance sheet figures.

### Use cases

- Verify corporate identity details such as legal representative, business scope, and registered office address.
- Retrieve current executive board members, their titles, birth years, and shareholdings.
- Track historical cash and share dividend plans alongside ex-dividend and payment dates.
- Access point-in-time financial summary metrics including cash reserves, total revenue, ROE, and pledge ratios.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/cninfo-com-cn/get-company-profile" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"stock_code": "600519"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `stock_code` | string | Yes | Security code as cninfo uses it: 6-digit A share (600519, 000001, 300750) or 5-digit Hong Kong code (00700). Pattern: ^[0-9A-Za-z]{4,8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dividend_count": 31,
  "dividends": [
    {
      "ex_dividend_date": "2026-06-26",
      "payment_date": "2026-06-26",
      "period": "2025年报",
      "plan": "10派280.2423元(含税)",
      "raw": {
        "F001V": "2025年报",
        "F007V": "10派280.2423元(含税)",
        "F018D": "2026-06-25",
        "F020D": "2026-06-26",
        "F023D": "2026-06-26"
      },
      "record_date": "2026-06-25"
    }
  ],
  "executive_count": 12,
  "executives": [
    {
      "birth_year": "1972",
      "education": "硕士研究生",
      "gender": "男",
      "name": "陈华",
      "person_id": "D251201031",
      "raw": {
        "F001V": "D251201031",
        "F002V": "陈华",
        "F005N": 0,
        "F009V": "董事长,党委书记",
        "F010V": "男",
        "F012N": null,
        "F012V": "1972",
        "F017V": "硕士研究生",
        "SEQID": 16130533972
      },
      "shares_held": 0,
      "title": "董事长,党委书记"
    }
  ],
  "industry_code": "012001",
  "metrics": {
    "as_of": "2026-12-26T00:00:00.000+00:00",
    "cash": 49926813769.81,
    "debt_to_assets_pct": 11.902,
    "float_shares": 1250081601,
    "goodwill": null,
    "net_profit": 64467425981.95,
    "pledge_ratio_pct": 0.15,
    "raw": {
      "ENDDATE": "2026-12-26T00:00:00.000+00:00",
      "F005N": 0.15,
      "F020N": 1250081601,
      "F021N": 1250081601,
      "F041N": 11.902,
      "F081N": 23.7708,
      "F089N": 130970743649.04,
      "F102N": 64467425981.95,
      "F109N": 49926813769.81,
      "F111N": 364538360.24,
      "F115N": null
    },
    "receivables": 364538360.24,
    "revenue": 130970743649.04,
    "roe_pct": 23.7708,
    "total_shares": 1250081601
  },
  "name": "贵州茅台",
  "observed_at_ms": 1798474749435,
  "org_name": "贵州茅台酒股份有限公司",
  "pinyin": "gzmt",
  "profile": {
    "a_share": {
      "code": "600519",
      "name": "贵州茅台"
    },
    "b_share": {
      "code": "",
      "name": ""
    },
    "business_scope": "茅台酒系列产品的生产与销售；饮料、食品、包装材料的生产、销售；防伪技术开发、信息产业相关产品的研制、开发；酒店经营管理、住宿、餐饮、娱乐、洗浴及停车场管理服务(具体内容以工商核定登记为准)。",
    "email": "mtdm@moutaichina.com",
    "english_name": "Kweichow Moutai Co., Ltd.",
    "established_date": "1999-11-20",
    "fax": "0851-22386193",
    "h_share": {
      "code": "",
      "name": ""
    },
    "history": "公司于1999年11月20日，由中国贵州茅台酒厂（集团）有限责任公司(现更名为中国贵州茅台酒厂有限责任公司)作为主发起人，并联合中国贵州茅台酒厂(集团)技术开发公司（现更名为贵州茅台酒厂技术开发公司）、贵州省轻纺集体工业联社、深圳清华大学研究院、中国食品发酵工业研究所、北京市糖业烟酒公司、江苏省糖烟酒总公司、上海...",
    "index_membership": [
      "ESG 300"
    ],
    "industry": "酒、饮料和精制茶制造业",
    "industry_code": "564501",
    "legal_representative": "陈华",
    "listing": {
      "funds_raised_wan": 220217.9475,
      "issue_price": 31.39,
      "lead_underwriter": "南方证券有限公司",
      "par_value": 1
    },
    "listing_date": "2001-08-27",
    "main_business": "贵州茅台酒系列产品的产品研制、酿造生产、包装和销售。",
    "market": "上交所",
    "office_address": "贵州省仁怀市茅台镇",
    "org_name": "贵州茅台酒股份有限公司",
    "phone": "0851-22386002",
    "raw": {
      "ASECCODE": "600519",
      "ASECNAME": "贵州茅台",
      "BSECCODE": "",
      "BSECNAME": "",
      "F001V": "Kweichow Moutai Co., Ltd.",
      "F002V": "",
      "F003V": "陈华",
      "F004V": "贵州省仁怀市茅台镇",
      "F005V": "贵州省仁怀市茅台镇",
      "F006D": "2001-08-27",
      "F006V": "564501",
      "F007N": 125008.1601,
      "F010D": "1999-11-20",
      "F011V": "www.moutaichina.com",
      "F012V": "mtdm@moutaichina.com",
      "F013V": "0851-22386002",
      "F014V": "0851-22386193",
      "F015V": "贵州茅台酒系列产品的产品研制、酿造生产、包装和销售。",
      "F016V": "茅台酒系列产品的生产与销售；饮料、食品、包装材料的生产、销售；防伪技术开发、信息产业相关产品的研制、开发；酒店经营管理、住宿、餐饮、娱乐、洗浴及停车场管理服务(具体内容以工商核定登记为准)。",
      "F017V": "公司于1999年11月20日，由中国贵州茅台酒厂（集团）有限责任公司(现更名为中国贵州茅台酒厂有限责任公司)作为主发起人，并联合中国贵州茅台酒厂(集团)技术开发公司（现更名为贵州茅台酒厂技术开发公司）、贵州省轻纺集体工业联社、深圳清华大学研究院、中国食品发酵工业研究所、北京市糖业烟酒公司、江苏省糖烟酒总公司、上海...",
      "F018V": "余思明",
      "F032V": "酒、饮料和精制茶制造业",
      "F042V": "",
      "F044V": "ESG 300,ESG 40,分析师指数,国证A50,国证Ａ指,国证红利,国证治理,沪深300,巨潮100,巨潮大盘,上证180,上证50,央视50,中证A100",
      "F052V": "",
      "F053V": "",
      "HSECCODE": "",
      "HSECNAME": "",
      "MARKET": "上交所",
      "ORGNAME": "贵州茅台酒股份有限公司"
    },
    "registered_address": "贵州省仁怀市茅台镇",
    "total_shares_wan": 125008.1601,
    "website": "www.moutaichina.com"
  },
  "source_url": "https://www.cninfo.com.cn/new/disclosure/stock?stockCode=600519&tabName=data",
  "statement_template": 1,
  "stock_code": "600519"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `name` | Short Chinese trading name of the company. |
| `profile.english_name` | Official registered English company name. |
| `profile.listing.issue_price` | Initial public offering price per share in RMB. |
| `metrics.roe_pct` | Return on equity expressed as a percentage. |
| `metrics.cash` | Reported cash balance in RMB as of the date specified in metrics.as_of. |
| `executives[].name` | Full name of the company officer or director. |
| `executives[].title` | Current job title or board role held by the executive. |
| `dividends[].plan` | Dividend distribution description, typically detailing cash payout per 10 shares. |
| `dividends[].ex_dividend_date` | Ex-dividend execution date in YYYY-MM-DD format. |

### Notes

- Accepts 6-digit Chinese A-share stock codes (such as 600519 or 000001); Hong Kong 5-digit stock codes are not supported and return not_found.
- Unrecognized or invalid stock codes result in a not_found error response.
- To look up ticker codes before querying, use [cninfo-com-cn/search-securities](search-securities.md), or retrieve detailed financial reports using [cninfo-com-cn/get-financial-statement](get-financial-statement.md).
- Data comes from Cninfo and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/cninfo-com-cn/get-company-profile.json`](../../../catalog/models/cninfo-com-cn/get-company-profile.json) · Store page: https://www.sandbase.ai/model/cninfo-com-cn/get-company-profile
