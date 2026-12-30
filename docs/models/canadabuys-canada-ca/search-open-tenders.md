# CanadaBuys open data Search Open Tenders API: pricing, parameters and code examples

`canadabuys-canada-ca/search-open-tenders` · data API · CanadaBuys open data · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/canadabuys-open-data.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=canadabuys-canada-ca%2Fsearch-open-tenders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search active Government of Canada tender notices by keyword, region, commodity code, or date to retrieve bid metadata, closing times, and notice links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=canadabuys-canada-ca%2Fsearch-open-tenders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=canadabuys-canada-ca%2Fsearch-open-tenders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "canadabuys-canada-ca/search-open-tenders"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('canadabuys-canada-ca/search-open-tenders', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("canadabuys-canada-ca/search-open-tenders", {});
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
	result, err := c.Run(ctx, "canadabuys-canada-ca/search-open-tenders", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/canadabuys-canada-ca/search-open-tenders` with the body above minus `model`.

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
| `closing_to` | string |  | Latest closing date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `closing_from` | string |  | Earliest closing date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_to` | string |  | Latest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `published_from` | string |  | Earliest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `trade_agreement` | string |  | Substring of an applicable trade agreement, e.g. `CFTA`, `CETA`, `WTO`, `NAFTA`.  |
| `region_of_delivery` | string |  | Substring of a region of delivery, English or French, accent-insensitive: `Ontario`, `Québec`, `National Capital Region`, `Canada`.  |

## Details

This API searches active Government of Canada federal tender notices currently open for bidding. It accepts optional filters including keywords, categories, commodity codes (UNSPSC or GSIN), trade agreements, buyer names, delivery regions, and publication or closing date ranges. It returns matching tender records containing metadata, classification codes, closing times, and links to official notice pages.

### Use cases

- Monitor active federal construction and repair solicitations located in specific delivery regions.
- Filter open procurement opportunities covered under specific trade agreements such as CFTA or CETA.
- Track upcoming tender deadlines by sorting active bids by earliest closing date.
- Look up reference numbers for matching tenders to retrieve detailed specifications via [canadabuys-canada-ca/get-tender](get-tender.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/canadabuys-canada-ca/search-open-tenders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `buyer` | string | No | Substring of the contracting entity or end-user entity name, English or French, e.g. `Defence Construction`, `Shared Services Canada`, `Parks Canada`. |
| `category` | string | No | Procurement category (file codes GD, SRV, CNST, SRVTGD). |
| `closing_from` | string | No | Earliest closing date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `closing_to` | string | No | Latest closing date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `cursor` | string | No | `next_cursor` from the previous page (a row offset into the filtered, sorted file). Pattern: ^[0-9]+$. |
| `gsin` | string | No | Legacy GSIN code or prefix, e.g. `N7030`. Pattern: ^\*?[A-Za-z0-9]{1,16}$. |
| `keyword` | string | No | Words matched (all of them, case- and accent-insensitive) against English and French title and description plus reference and solicitation numbers. |
| `limit` | number | No | Rows per page. |
| `published_from` | string | No | Earliest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `published_to` | string | No | Latest publication date, YYYY-MM-DD (inclusive). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `region_of_delivery` | string | No | Substring of a region of delivery, English or French, accent-insensitive: `Ontario`, `Québec`, `National Capital Region`, `Canada`. |
| `sort` | string | No | Order; ties break on reference number. |
| `trade_agreement` | string | No | Substring of an applicable trade agreement, e.g. `CFTA`, `CETA`, `WTO`, `NAFTA`. |
| `unspsc` | string | No | UNSPSC code or prefix, e.g. `72` (construction services) or `43211500`. Pattern: ^\*?[0-9]{1,8}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "next_cursor": "20",
  "observed_at_ms": 1798437950899,
  "open_tenders_in_file": 968,
  "query": {
    "buyer": null,
    "category": null,
    "closing_from": null,
    "closing_to": null,
    "gsin": null,
    "keyword": null,
    "limit": 20,
    "offset": 0,
    "published_from": null,
    "published_to": null,
    "region_of_delivery": null,
    "sort": "closing_date_asc",
    "trade_agreement": null,
    "unspsc": null
  },
  "records": [
    {
      "amendment_date": "2023-06-20",
      "amendment_number": "001",
      "buyer_name": "Contracting and Material Services - Ontario",
      "categories": [
        {
          "code": "CNST",
          "label": "Construction",
          "name": "construction"
        }
      ],
      "closing_date_time": "2023-07-12T10:00:00",
      "end_user_entity": null,
      "gsin": [],
      "notice_type": "Request for Proposal",
      "notice_url": "https://canadabuys.canada.ca/en/tender-opportunities/tender-notice/cb-6546-76189681",
      "procurement_method": "Competitive - Open bidding",
      "publication_date": "2023-06-19",
      "reference_number": "cb-6546-76189681",
      "regions_of_delivery": [
        "Kingston"
      ],
      "solicitation_number": "21421-23-4419876-001-001",
      "status": "Open",
      "title": "UPS Batteries - Millhaven Institution",
      "trade_agreements": [
        "Canadian Free Trade Agreement (CFTA)"
      ],
      "unspsc": [
        {
          "code": "26111700",
          "description": "Batteries and cells and accessories"
        }
      ]
    }
  ],
  "source": {
    "attribution": "Contains information licensed under the Open Government Licence – Canada (CanadaBuys open data, Public Services and Procurement Canada).",
    "file_url": "https://canadabuys.canada.ca/opendata/pub/openTenderNotice-ouvertAvisAppelOffres.csv",
    "last_modified": "Sun, 27 Dec 2026 11:20:16 GMT",
    "licence": "Open Government Licence - Canada",
    "licence_url": "https://open.canada.ca/en/open-government-licence-canada"
  },
  "total_count": 968
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of tender records returned in the current page. |
| `next_cursor` | The row offset string to pass into the cursor parameter to retrieve the next page of results. |
| `total_count` | The total number of open tender records matching the query filters. |
| `records[].reference_number` | The unique CanadaBuys identifier for the tender notice, used to fetch full details. |
| `records[].solicitation_number` | The procurement solicitation or requisition identifier assigned by the buyer organization. |
| `records[].closing_date_time` | The bid submission deadline formatted as an ISO 8601 date-time string (YYYY-MM-DDTHH:mm:ss). |
| `records[].categories[].code` | The standard procurement category code, such as GD (Goods), CNST (Construction), or SRVTGD (Services related to goods). |
| `records[].regions_of_delivery[]` | A geographical location or administrative region where the contracted goods or services must be delivered. |
| `records[].unspsc[].code` | The numeric United Nations Standard Products and Services Code associated with the procurement. |
| `records[].notice_url` | The direct HTTPS URL to view the official tender notice and attachments on CanadaBuys. |

### Notes

- Date filter parameters (`closing_from`, `closing_to`, `published_from`, `published_to`) must be formatted as YYYY-MM-DD.
- Pagination is controlled using the numeric string offset returned in `next_cursor` passed into the `cursor` parameter.
- A response with zero records is normal when applying narrow filters, as the dataset only includes tenders actively open for bidding today.
- To view full tender descriptions, contact points, and direct links to bidding systems, use the `reference_number` with [canadabuys-canada-ca/get-tender](get-tender.md).
- Data comes from CanadaBuys open data and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/canadabuys-canada-ca/search-open-tenders.json`](../../../catalog/models/canadabuys-canada-ca/search-open-tenders.json) · Store page: https://www.sandbase.ai/model/canadabuys-canada-ca/search-open-tenders
