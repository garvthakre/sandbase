# CanadaBuys open data Search Awards API: pricing, parameters and code examples

`canadabuys-canada-ca/search-awards` · data API · CanadaBuys open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/canadabuys-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=canadabuys-canada-ca%2Fsearch-awards#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Who won federal contracts, for how much, from which department: competitive intelligence, supplier due diligence, spend by category.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=canadabuys-canada-ca%2Fsearch-awards#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=canadabuys-canada-ca%2Fsearch-awards#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "canadabuys-canada-ca/search-awards"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('canadabuys-canada-ca/search-awards', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("canadabuys-canada-ca/search-awards", {});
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
	result, err := c.Run(ctx, "canadabuys-canada-ca/search-awards", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/canadabuys-canada-ca/search-awards` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `gsin` | string |  | Legacy GSIN code or prefix, e.g. `N7030`. Pattern: ^\*?[A-Za-z0-9]{1,16}$.  |
| `sort` | string |  | Order; ties break on reference number.  |
| `buyer` | string |  | Substring of the contracting entity or end-user entity name, English or French, e.g. `Defence Construction`, `Shared Services Canada`, `Parks Canada`.  |
| `limit` | number |  | Rows per page.  |
| `cursor` | string |  | `next_cursor` from the previous page (a row offset into the filtered, sorted file). Pattern: ^[0-9]+$.  |
| `unspsc` | string |  | UNSPSC code or prefix, e.g. `72` (construction services) or `43211500`. Pattern: ^\*?[0-9]{1,8}$.  |
| `keyword` | string |  | Words matched (all of them, case- and accent-insensitive) against English and French title and description plus reference and solicitation numbers.  |
| `category` | string |  | Procurement category (file codes GD, SRV, CNST, SRVTGD).  |
| `supplier` | string |  | Substring of the supplier's legal name, case- and accent-insensitive.  |
| `awarded_to` | string |  | Latest contract award date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `fiscal_year` | string |  | Fiscal year of publication, `YYYY-YYYY` (April 1 to March 31), from `2022-2023` to the current year. Default: the current fiscal year. Pattern: ^20[0-9]{2}-20[0-9]{2}$.  |
| `awarded_from` | string |  | Earliest contract award date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `min_total_value` | number |  | Only awards whose total contract value is at least this amount (in the award's own currency, almost always CAD).  |
| `trade_agreement` | string |  | Substring of an applicable trade agreement, e.g. `CFTA`, `CETA`, `WTO`, `NAFTA`.  |
| `region_of_delivery` | string |  | Substring of a region of delivery, English or French, accent-insensitive: `Ontario`, `Québec`, `National Capital Region`, `Canada`.  |

## Details

This API searches Government of Canada federal contract award notices published in a specified fiscal year from 2022-2023 onward. It accepts optional query parameters to filter by keyword, supplier legal name, buyer department, award dates, commodity classifications, and minimum contract value. Responses include contract amounts, supplier and buyer locations, procurement methods, and direct links to the official notices.

### Use cases

- Track historical contract awards and total contract values won by specific suppliers.
- Analyze federal department spending across procurement categories and geographic delivery regions.
- Evaluate typical contract sizes and procurement methods for specific UNSPSC or GSIN commodity codes.
- Perform competitive intelligence on past winners of tenders across specific trade agreements.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/canadabuys-canada-ca/search-awards" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `awarded_from` | string | No | Earliest contract award date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `awarded_to` | string | No | Latest contract award date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `buyer` | string | No | Substring of the contracting entity or end-user entity name, English or French, e.g. `Defence Construction`, `Shared Services Canada`, `Parks Canada`. |
| `category` | string | No | Procurement category (file codes GD, SRV, CNST, SRVTGD). |
| `cursor` | string | No | `next_cursor` from the previous page (a row offset into the filtered, sorted file). Pattern: ^[0-9]+$. |
| `fiscal_year` | string | No | Fiscal year of publication, `YYYY-YYYY` (April 1 to March 31), from `2022-2023` to the current year. Default: the current fiscal year. Pattern: ^20[0-9]{2}-20[0-9]{2}$. |
| `gsin` | string | No | Legacy GSIN code or prefix, e.g. `N7030`. Pattern: ^\*?[A-Za-z0-9]{1,16}$. |
| `keyword` | string | No | Words matched (all of them, case- and accent-insensitive) against English and French title and description plus reference and solicitation numbers. |
| `limit` | number | No | Rows per page. |
| `min_total_value` | number | No | Only awards whose total contract value is at least this amount (in the award's own currency, almost always CAD). |
| `region_of_delivery` | string | No | Substring of a region of delivery, English or French, accent-insensitive: `Ontario`, `Québec`, `National Capital Region`, `Canada`. |
| `sort` | string | No | Order; ties break on reference number. |
| `supplier` | string | No | Substring of the supplier's legal name, case- and accent-insensitive. |
| `trade_agreement` | string | No | Substring of an applicable trade agreement, e.g. `CFTA`, `CETA`, `WTO`, `NAFTA`. |
| `unspsc` | string | No | UNSPSC code or prefix, e.g. `72` (construction services) or `43211500`. Pattern: ^\*?[0-9]{1,8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "award_notices_in_file": 5987,
  "count": 20,
  "next_cursor": "20",
  "observed_at_ms": 1798437950504,
  "query": {
    "awarded_from": null,
    "awarded_to": null,
    "buyer": null,
    "category": null,
    "fiscal_year": "2026-2027",
    "gsin": null,
    "keyword": null,
    "limit": 20,
    "min_total_value": null,
    "offset": 0,
    "region_of_delivery": null,
    "sort": "award_date_desc",
    "supplier": null,
    "trade_agreement": null,
    "unspsc": null
  },
  "records": [
    {
      "amendment_date": null,
      "amendment_number": "000",
      "amendment_type": null,
      "award_date": "2031-03-31",
      "buyer": {
        "city": "Ottawa",
        "name": "National Research Council of Canada (NRC)",
        "province": "ON"
      },
      "categories": [
        {
          "code": "GD",
          "label": "Goods",
          "name": "goods"
        }
      ],
      "contract_amount": 0,
      "contract_end_date": "2031-03-31",
      "contract_number": "2000584",
      "contract_start_date": "2026-12-21",
      "currency": "CAD",
      "description": "The Department of National Research Council Canada (NRC), Human Health Therapeutics Research Centre, requires the supply and delivery of Specific Pathogen-Fr...",
      "end_user_entity": null,
      "gsin": [],
      "instrument_type": null,
      "limited_tendering_reason": null,
      "notice_type": "Advance Contract Award Notice",
      "notice_url": "https://canadabuys.canada.ca/en/tender-opportunities/award-notice/cb-433-91683905",
      "procurement_method": "Advance contract award notice",
      "publication_date": "2026-12-21",
      "reference_number": "cb-433-91683905",
      "regions_of_delivery": [
        "National Capital Region (NCR)"
      ],
      "selection_criteria": "Variations or combinations of the above methods",
      "solicitation_number": "26-58014",
      "status": "Active",
      "supplier": {
        "city": "Saint-Constant",
        "country": "Canada",
        "legal_name": "Charles River Laboratories",
        "province": "Quebec"
      },
      "title": "Acquisition of Specific Pathogen Free Live Animals",
      "total_contract_value": 1250000,
      "trade_agreements": [
        "Canada-Colombia Free Trade Agreement"
      ],
      "unspsc": [
        {
          "code": "10100000",
          "description": "Live animals"
        }
      ]
    }
  ],
  "source": {
    "attribution": "Contains information licensed under the Open Government Licence – Canada (CanadaBuys open data, Public Services and Procurement Canada).",
    "file_url": "https://canadabuys.canada.ca/opendata/pub/2026-2027-awardNotice-avisAttribution.csv",
    "last_modified": "Sun, 27 Dec 2026 10:30:15 GMT",
    "licence": "Open Government Licence - Canada",
    "licence_url": "https://open.canada.ca/en/open-government-licence-canada"
  },
  "total_count": 5987
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].reference_number` | Unique reference identifier assigned to the award notice. |
| `records[].supplier.legal_name` | Registered legal name of the vendor awarded the contract. |
| `records[].buyer.name` | Name of the government department or agency issuing the contract. |
| `records[].total_contract_value` | Total value of the contract over its duration in the award currency. |
| `records[].currency` | Three-letter currency code for all monetary figures, usually CAD. |
| `records[].award_date` | Date the contract was awarded, in YYYY-MM-DD format. |
| `records[].unspsc[].code` | UNSPSC commodity classification code for the procured goods or services. |
| `records[].notice_url` | Direct URL to the full award notice on the CanadaBuys portal. |
| `next_cursor` | Pagination cursor offset string to supply in the next request, or null when on the last page. |

### Notes

- Searches default to the current fiscal year; set `fiscal_year` to a string formatted as `YYYY-YYYY` (such as `2024-2025`) to search historical files back to `2022-2023`.
- Pagination is handled via row offsets; pass the returned `next_cursor` value into the `cursor` query parameter to fetch subsequent pages.
- To search active or upcoming procurement opportunities instead of completed awards, use [canadabuys-canada-ca/search-open-tenders](search-open-tenders.md).
- Data comes from CanadaBuys open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/canadabuys-canada-ca/search-awards.json`](../../../catalog/models/canadabuys-canada-ca/search-awards.json) · Store page: https://www.sandbase.ai/model/canadabuys-canada-ca/search-awards
