# Alberta Purchasing Connection Search Postings API: pricing, parameters and code examples

`purchasing-alberta-ca/search-postings` · data API · Alberta Purchasing Connection · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/alberta-purchasing-connection.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=purchasing-alberta-ca%2Fsearch-postings#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover tenders, notices and awards; take `reference_number` into `get_posting`.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=purchasing-alberta-ca%2Fsearch-postings#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=purchasing-alberta-ca%2Fsearch-postings#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "purchasing-alberta-ca/search-postings"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('purchasing-alberta-ca/search-postings', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("purchasing-alberta-ca/search-postings", {});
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
	result, err := c.Run(ctx, "purchasing-alberta-ca/search-postings", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/purchasing-alberta-ca/search-postings` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `query` | string |  | Free text matched against titles, descriptions and solicitation numbers (e.g. 'wildfire', '935775'); several terms or quoted phrases joined with OR are fine. Omit or leave blank to list everything.  |
| `cursor` | string |  | Continuation from a previous call's next_cursor (the 0-based page index). Use the same filters and page_size. Pattern: ^[0-9]{1,6}$.  |
| `sort_by` | string |  | Sort field (the only two the site offers).  |
| `statuses` | array |  | Status codes from list_codes('opportunity-status'): OPEN, CLOSED, EVALUATION, SELECTION, AWARD, CANCELLED, UNAWARDABLE, EXPIRED. Any letter case; folded to the table's spelling.  |
| `page_size` | number |  | Rows per page.  |
| `categories` | array |  | Category codes from list_codes('opportunity-category'): SRV (services), GD (goods), CNST (construction). Any letter case; folded to the table's spelling.  |
| `query_mode` | string |  | 'standard' is the site's default keyword search; 'enhanced' adds the site's semantic matching (more, looser results).  |
| `post_date_to` | string |  | Latest post date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `unspsc_codes` | array |  | 8-digit UNSPSC codes as strings (segment, family, class or commodity level), e.g. '77000000'. See search_unspsc_codes.  |
| `close_date_to` | string |  | Latest close date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `organizations` | array |  | Contracting organization display names exactly as the site spells them (facet values or list_organizations names), e.g. 'City of Calgary'.  |
| `include_facets` | boolean |  | Return facet counts (status, category, organization, region, solicitation/opportunity/agreement type, UNSPSC) for the filtered result set. Organization and UNSPSC facets can be several hundred rows.  |
| `post_date_from` | string |  | Earliest post date (inclusive), YYYY-MM-DD, Alberta local date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `sort_direction` | string |  | Sort direction.  |
| `agreement_types` | array |  | Trade agreement codes from list_codes('trade-agreement'), e.g. TA-01 (not applicable), APC-TA-NWPTA. Any letter case; folded to the table's spelling.  |
| `close_date_from` | string |  | Earliest close date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `delivery_regions` | array |  | Region of delivery display names (facet values or list_codes('region-of-delivery') display values), e.g. 'Edmonton', 'Alberta'.  |
| `opportunity_types` | array |  | Posting type codes from list_codes('opportunity-posting-type'): OPEN-COMPETITIVE, LIMITED, NOTICE, INFORMATIONAL, UNDER-THRESHOLD, LIMITED-UNDER-THRESHOLD. Any letter case; folded to the table's spelling.  |
| `solicitation_types` | array |  | Solicitation type codes from list_codes('opportunity-solicitation-type'): RFP, ITB, RFQ, NRFP, NOA, ACAN, RFEI, NOI, NOS, NPP, SOW, PQR, RFQual, APC-NA. Any letter case; folded to the table's spelling.  |

## Details

This API searches public procurement postings from the Alberta Purchasing Connection. It accepts free-text queries, date ranges, and categorical filters such as status, UNSPSC commodity codes, organization names, and delivery regions. It returns a paginated list of tender notices and awards along with posting metadata and optional facet counts.

### Use cases

- Monitor newly published competitive RFPs and tenders from public sector entities across Alberta.
- Track open bidding opportunities filtered by specific UNSPSC commodity codes or trade agreements.
- Identify procurement opportunities issued by a specific municipality, ministry, or agency.
- Collect reference numbers to fetch full posting details, contacts, and bid requirements via [purchasing-alberta-ca/get-posting](get-posting.md).

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/purchasing-alberta-ca/search-postings" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `agreement_types` | array<string> | No | Trade agreement codes from list_codes('trade-agreement'), e.g. TA-01 (not applicable), APC-TA-NWPTA. Any letter case; folded to the table's spelling. |
| `categories` | array<string> | No | Category codes from list_codes('opportunity-category'): SRV (services), GD (goods), CNST (construction). Any letter case; folded to the table's spelling. |
| `close_date_from` | string | No | Earliest close date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `close_date_to` | string | No | Latest close date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `cursor` | string | No | Continuation from a previous call's next_cursor (the 0-based page index). Use the same filters and page_size. Pattern: ^[0-9]{1,6}$. |
| `delivery_regions` | array<string> | No | Region of delivery display names (facet values or list_codes('region-of-delivery') display values), e.g. 'Edmonton', 'Alberta'. |
| `include_facets` | boolean | No | Return facet counts (status, category, organization, region, solicitation/opportunity/agreement type, UNSPSC) for the filtered result set. Organization and UNSPSC facets can be several hundred rows. |
| `opportunity_types` | array<string> | No | Posting type codes from list_codes('opportunity-posting-type'): OPEN-COMPETITIVE, LIMITED, NOTICE, INFORMATIONAL, UNDER-THRESHOLD, LIMITED-UNDER-THRESHOLD. Any letter case; folded to the table's spelling. |
| `organizations` | array<string> | No | Contracting organization display names exactly as the site spells them (facet values or list_organizations names), e.g. 'City of Calgary'. |
| `page_size` | number | No | Rows per page. |
| `post_date_from` | string | No | Earliest post date (inclusive), YYYY-MM-DD, Alberta local date. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `post_date_to` | string | No | Latest post date (inclusive), YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `query` | string | No | Free text matched against titles, descriptions and solicitation numbers (e.g. 'wildfire', '935775'); several terms or quoted phrases joined with OR are fine. Omit or leave blank to list everything. |
| `query_mode` | string | No | 'standard' is the site's default keyword search; 'enhanced' adds the site's semantic matching (more, looser results). |
| `solicitation_types` | array<string> | No | Solicitation type codes from list_codes('opportunity-solicitation-type'): RFP, ITB, RFQ, NRFP, NOA, ACAN, RFEI, NOI, NOS, NPP, SOW, PQR, RFQual, APC-NA. Any letter case; folded to the table's spelling. |
| `sort_by` | string | No | Sort field (the only two the site offers). |
| `sort_direction` | string | No | Sort direction. |
| `statuses` | array<string> | No | Status codes from list_codes('opportunity-status'): OPEN, CLOSED, EVALUATION, SELECTION, AWARD, CANCELLED, UNAWARDABLE, EXPIRED. Any letter case; folded to the table's spelling. |
| `unspsc_codes` | array<string> | No | 8-digit UNSPSC codes as strings (segment, family, class or commodity level), e.g. '77000000'. See search_unspsc_codes. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 20,
  "facets": null,
  "next_cursor": "1",
  "observed_at_ms": 1798441847938,
  "page": 0,
  "page_size": 20,
  "postings": [
    {
      "additional_requirements": null,
      "agreement_type": "TA-01",
      "amended": true,
      "bid_security": null,
      "category": "SRV",
      "close_date_time": "2026-12-30T10:00:59",
      "commodity_codes": [
        {
          "code": "43230000",
          "title": "Software"
        }
      ],
      "contracting_organization": "Technology and Innovation",
      "contracting_organization_id": "621db592-92c0-464e-874b-ac6bff73866b",
      "external_origin_link": null,
      "id": "7d49fd83-dddb-40c3-af84-938445d0ae55",
      "is_notice": false,
      "is_reopened": true,
      "opportunity_type": "OPEN-COMPETITIVE",
      "post_date_time": "2026-12-27T17:20:43",
      "project_description": "Technology and Innovation has a requirement for the renewal of maintenance and support for the F5 hardware infrastructure across both NCC and JJB sites. The ...",
      "question_submission_details": "All questions regarding this RFQ must be submitted in writing by email to GoA.ITProcurement@gov.ab.ca before the question submission deadline specified.",
      "reference_number": "AB-2026-08254",
      "regions_of_delivery": [
        "Alberta"
      ],
      "short_title": "F5 Maintenance and license renewal RFQ",
      "solicitation_number": "SR6040168899",
      "solicitation_type": "RFQ",
      "source_url": "https://purchasing.alberta.ca/posting/AB-2026-08254",
      "status": "OPEN",
      "submission_details": null,
      "title": "Technology and Innovation - Request for Quotes - F5 Maintenance and license renewal RFQ"
    }
  ],
  "query": null,
  "query_mode": "standard",
  "sort_by": "post_date",
  "sort_direction": "desc",
  "source_url": "https://purchasing.alberta.ca/search",
  "time_zone": "America/Edmonton",
  "total_count": 22012
}
```

### Response fields

| Field | Meaning |
|---|---|
| `postings[].reference_number` | The unique posting identifier formatted as AB-YYYY-NNNNN, used to look up detailed posting records. |
| `postings[].title` | The complete display title of the procurement posting including organization and solicitation type. |
| `postings[].status` | The current posting lifecycle status, such as OPEN, CLOSED, or AWARD. |
| `postings[].post_date_time` | The local publication date and time formatted as ISO 8601 without timezone offset (America/Edmonton). |
| `postings[].close_date_time` | The bid closing deadline formatted as ISO 8601 local date-time (America/Edmonton). |
| `postings[].commodity_codes[].code` | The 8-digit UNSPSC code associated with the posting's goods or services classification. |
| `postings[].contracting_organization` | The display name of the public body or organization issuing the solicitation. |
| `next_cursor` | The zero-based page index string to pass into the cursor parameter of the next request to fetch the subsequent page. |
| `total_count` | The total number of procurement postings matching the search criteria across all pages. |

### Notes

- Pagination uses the zero-based page index returned in `next_cursor`; pass this string back into `cursor` with the identical filter set to retrieve the next page (up to 100 items per call via `page_size`).
- Dates for `post_date_from`, `post_date_to`, `close_date_from`, and `close_date_to` must strictly follow the `YYYY-MM-DD` format and operate in Alberta local time (`America/Edmonton`).
- Query values for categories, trade agreements, and solicitation types must match standardized codes available through [purchasing-alberta-ca/list-codes](list-codes.md).
- Returning zero matches (`count: 0`, `postings: []`) is a valid response when no postings meet the specified criteria.
- Data comes from Alberta Purchasing Connection and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/purchasing-alberta-ca/search-postings.json`](../../../catalog/models/purchasing-alberta-ca/search-postings.json) · Store page: https://www.sandbase.ai/model/purchasing-alberta-ca/search-postings
