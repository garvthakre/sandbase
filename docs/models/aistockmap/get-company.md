# Aistockmap Company Profile API: pricing, parameters and code examples

`aistockmap/get-company` · data API · Aistockmap · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/aistockmap.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=aistockmap%2Fget-company#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use after search_companies when you have a code (or paste a https://aistockmap.com/c/{code}/ URL).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-company#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=aistockmap%2Fget-company#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "aistockmap/get-company", "code": "2330"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('aistockmap/get-company', {'code': '2330'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("aistockmap/get-company", {
  "code": "2330"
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
	result, err := c.Run(ctx, "aistockmap/get-company", sandbase.Params{
		"code": "2330",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/aistockmap/get-company` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `url` | string |  | Alternatively a company page URL https://aistockmap.com/c/{code}/.  |
| `code` | string |  | Stock code as Aistockmap uses it: TW 4-6 digit code (2330, 00400A), US ticker (NVDA), JP {code}.JP, KR {code}.KS. Case-insensitive; normalized to upper case. Pattern: ^[A-Za-z0-9][A-Za-z0-9.\-]{0,11}$.  |

## Details

This API returns profile metadata, thematic classifications, and the latest trading quote for a single company or ETF. It accepts either a stock ticker symbol or an Aistockmap company page URL as input. For Taiwan-listed assets, the response includes a full MOPS registry profile, while other supported markets return basic registry data.

### Use cases

- Populating a company overview page with executive contacts, capital structure, and registry information.
- Displaying the latest trading price, volume, and one-day percentage change alongside corporate details.
- Categorizing stocks by mapping their associated thematic industry and technology topics.
- Resolving company identities and profile details immediately following a search query.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/aistockmap/get-company" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"code": "2330"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `code` | string | No | Stock code as Aistockmap uses it: TW 4-6 digit code (2330, 00400A), US ticker (NVDA), JP {code}.JP, KR {code}.KS. Case-insensitive; normalized to upper case. Pattern: ^[A-Za-z0-9][A-Za-z0-9.\-]{0,11}$. |
| `url` | string | No | Alternatively a company page URL https://aistockmap.com/c/{code}/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "code": "2330",
  "is_etf": false,
  "market": "tw",
  "name": "台積電",
  "observed_at_ms": 1798477706442,
  "profile": {
    "address": "新竹科學園區力行六路8號",
    "chairman": "魏哲家",
    "company_name": "台灣積體電路製造股份有限公司",
    "currency": "TWD",
    "email": "invest@tsmc.com",
    "financial_report_type": 1,
    "foreign_registration_country": "－",
    "general_manager": "總裁: 魏哲家",
    "industry_code": 24,
    "industry_name": "半導體業",
    "issued_common_shares": 25932364970,
    "listing_date": "1994-09-05",
    "paid_in_capital": 259323649700,
    "par_value_per_share": 10,
    "phone": "03-5636688",
    "preferred_shares": 0,
    "private_placement_shares": 0,
    "report_date": 1151223,
    "short_name": "台積電",
    "spokesperson": "黃仁昭",
    "spokesperson_title": "資深副總經理暨財務長",
    "stock_type": "COMMON",
    "tax_id": 22099131,
    "website": "https://www.tsmc.com"
  },
  "quote": {
    "change_1d_percent": 0,
    "code": "2330",
    "price": 2120,
    "url": "https://aistockmap.com/c/2330/",
    "volume": 18463792
  },
  "topic_count": 6,
  "topics": [
    "cowos-advanced-packaging"
  ],
  "url": "https://aistockmap.com/c/2330/"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `code` | Stock code or ticker symbol normalized to uppercase. |
| `is_etf` | Boolean flag indicating whether the entity is an exchange-traded fund. |
| `market` | Two-letter market code where the security trades, such as "tw". |
| `name` | Common or localized display name of the company. |
| `profile.paid_in_capital` | Total paid-in capital reported in the company's local reporting currency. |
| `profile.listing_date` | The date the security was listed, formatted as YYYY-MM-DD. |
| `quote.price` | Most recent trading price in local currency units. |
| `quote.change_1d_percent` | Price change over the prior trading day expressed as a percentage. |
| `quote.volume` | Total share volume traded during the latest session. |
| `topics[]` | Slugs of thematic topics or industrial classifications associated with the company. |

### Notes

- Provide either `code` (e.g., TW codes like "2330", US tickers like "NVDA", or dot-suffixed codes like ".JP" and ".KS") or a full Aistockmap company `url`.
- The `profile` field will be null if no registry record exists for the code, and `quote` will be null if market pricing is unavailable.
- To look up valid company codes by keyword or company name, use [aistockmap/search-companies](search-companies.md).
- Data comes from Aistockmap and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/aistockmap/get-company.json`](../../../catalog/models/aistockmap/get-company.json) · Store page: https://www.sandbase.ai/model/aistockmap/get-company
