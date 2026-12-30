# AusTender Contracts by Date API: pricing, parameters and code examples

`tenders-gov-au/contracts-by-date` · data API · AusTender · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/austender.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenders-gov-au%2Fcontracts-by-date#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Use for 'what was published/started/ends between X and Y'.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenders-gov-au%2Fcontracts-by-date#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenders-gov-au%2Fcontracts-by-date#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenders-gov-au/contracts-by-date", "from": "2026-09-28T00:00:00Z", "to": "2026-09-28T02:00:00Z"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenders-gov-au/contracts-by-date', {'from': '2026-09-28T00:00:00Z', 'to': '2026-09-28T02:00:00Z'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenders-gov-au/contracts-by-date", {
  "from": "2026-09-28T00:00:00Z",
  "to": "2026-09-28T02:00:00Z"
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
	result, err := c.Run(ctx, "tenders-gov-au/contracts-by-date", sandbase.Params{
		"from": "2026-09-28T00:00:00Z",
		"to": "2026-09-28T02:00:00Z",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenders-gov-au/contracts-by-date` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `to` | string | yes | Window end, UTC; must be after `from`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$.  |
| `from` | string | yes | Window start, inclusive, UTC, e.g. `2026-09-28T00:00:00Z`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$.  |
| `limit` | number |  | Maximum contract records to return in this call (the API page holds up to 100 releases).  |
| `cursor` | string |  | Opaque continuation from a previous call's `next_cursor`. Pattern: ^[0-9]{1,3}@[A-Za-z0-9._=-]*$.  |
| `date_type` | string |  | Which contract date the window applies to (the API's DateType path segment).  |

## Details

This API retrieves Commonwealth of Australia contract notices from AusTender within a specified UTC date window. Queries can target publication, modification, contract start, or contract end dates. Each record contains contract identifiers, buyer and supplier details with Australian Business Numbers (ABNs), UNSPSC classifications, AUD values, and procurement method metadata.

### Use cases

- Monitor newly published Australian government contracts on an hourly or daily schedule.
- Identify Commonwealth contracts scheduled to end within an upcoming date range.
- Track which suppliers and ABNs were awarded contracts starting in a specific quarter.
- Analyze the usage of limited tender exemptions across government departments over time.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenders-gov-au/contracts-by-date" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"from": "2026-09-28T00:00:00Z", "to": "2026-09-28T02:00:00Z"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from a previous call's `next_cursor`. Pattern: ^[0-9]{1,3}@[A-Za-z0-9._=-]*$. |
| `date_type` | string | No | Which contract date the window applies to (the API's DateType path segment). |
| `from` | string | Yes | Window start, inclusive, UTC, e.g. `2026-09-28T00:00:00Z`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$. |
| `limit` | number | No | Maximum contract records to return in this call (the API page holds up to 100 releases). |
| `to` | string | Yes | Window end, UTC; must be after `from`. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}T[0-9]{2}:[0-9]{2}:[0-9]{2}Z$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 69,
  "has_next": false,
  "license": "https://creativecommons.org/licenses/by/3.0/au/",
  "next_cursor": null,
  "observed_at_ms": 1798473310926,
  "package_published_at": "2026-09-28T01:59:58Z",
  "query": {
    "cursor": null,
    "date_type": "contractPublished",
    "from": "2026-09-28T00:00:00Z",
    "limit": 100,
    "to": "2026-09-28T02:00:00Z"
  },
  "records": [
    {
      "award_date": "2026-09-28T01:59:58Z",
      "award_id": "CN4278352-3eecded9eb6d4716be42e18b74041229",
      "buyer": {
        "abn": "48882817243",
        "contact_email": "tenders@finance.gov.au",
        "contact_name": null,
        "contact_phone": null,
        "country": null,
        "id": "ebdd14140dcd0420c696b4d1cc899234",
        "locality": null,
        "name": "Commonwealth Superannuation Corporation",
        "postal_code": null,
        "region": null,
        "street_address": null
      },
      "cn_id": "CN4278352",
      "contract_end": "2027-08-13T14:00:00Z",
      "contract_start": "2026-08-13T14:00:00Z",
      "currency": "AUD",
      "date_signed": "2026-09-28T01:59:58Z",
      "description": "Division 296 Implementation Project Management Services",
      "exemption": "App A: 14. Contracts for labour hire.",
      "exemption_code": "LH",
      "limited_tender_exempt": "1",
      "limited_tender_reason": null,
      "limited_tender_reason_code": null,
      "ocid": "prod-fd7a514e82824044a7feecd9892a8d35",
      "procurement_method": "limited",
      "procurement_method_details": "Limited tender",
      "published_at": "2026-09-28T01:59:58Z",
      "release_id": "prod-fd7a514e82824044a7feecd9892a8d35-f736d91b807e381caed6312c50bc4ce7",
      "source_url": "https://api.tenders.gov.au/ocds/findById/CN4278352",
      "status": "active",
      "supplier": {
        "abn": "31006639096",
        "contact_email": "procurement.services@csc.gov.au",
        "contact_name": "Procurement Services",
        "contact_phone": null,
        "country": "AUSTRALIA",
        "id": "4da4f24154434aa8af7f10c85aed8f70",
        "locality": "Avenel",
        "name": "Grajoa Investments Pty. Ltd.",
        "postal_code": "3664",
        "region": "VIC",
        "street_address": null
      },
      "title": "CON106132",
      "unspsc_codes": [
        "80101600"
      ],
      "value": 328130
    }
  ],
  "releases_in_page": 69,
  "source_url": "https://api.tenders.gov.au/ocds/findByDates/contractPublished/2026-09-28T00:00:00Z/2026-09-28T02:00:00Z"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `records[].cn_id` | The AusTender Contract Notice identifier. |
| `records[].title` | The internal reference title or contract number assigned by the agency. |
| `records[].description` | A brief description of the goods or services procured under the contract. |
| `records[].value` | Total contract value in Australian Dollars (AUD). |
| `records[].contract_start` | The start date and time of the contract period in ISO 8601 UTC format. |
| `records[].contract_end` | The end date and time of the contract period in ISO 8601 UTC format. |
| `records[].buyer.abn` | The Australian Business Number (ABN) of the purchasing government entity. |
| `records[].supplier.name` | The legal or trading name of the awarded supplier. |
| `records[].procurement_method` | The procurement approach used, such as 'limited' or 'open'. |
| `records[].unspsc_codes[]` | United Nations Standard Products and Services Code identifying the category of the procurement. |

### Notes

- Dates for `from` and `to` must be formatted as complete UTC timestamps matching `YYYY-MM-DDTHH:MM:SSZ`, and `to` must be strictly after `from`.
- Pagination is handled via the opaque `next_cursor` string; pass this into the `cursor` parameter on subsequent requests to resume where the previous page ended.
- Pages contain up to 100 releases by default, which can be restricted using the `limit` parameter.
- To look up the full historical amendments or specifics for a particular contract notice ID, use [tenders-gov-au/contract-detail](contract-detail.md).
- Data comes from AusTender and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenders-gov-au/contracts-by-date.json`](../../../catalog/models/tenders-gov-au/contracts-by-date.json) · Store page: https://www.sandbase.ai/model/tenders-gov-au/contracts-by-date
