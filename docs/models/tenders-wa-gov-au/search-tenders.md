# Tenders WA (tenders.wa.gov.au) Search Tenders API: pricing, parameters and code examples

`tenders-wa-gov-au/search-tenders` · data API · Tenders WA (tenders.wa.gov.au) · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/tenders-wa-tenders-wa-gov-au.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=tenders-wa-gov-au%2Fsearch-tenders#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search Western Australian government tender notices by keywords, dates, region, agency, or UNSPSC code to retrieve matching procurement opportunities.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Fsearch-tenders#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=tenders-wa-gov-au%2Fsearch-tenders#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "tenders-wa-gov-au/search-tenders"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('tenders-wa-gov-au/search-tenders', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("tenders-wa-gov-au/search-tenders", {});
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
	result, err := c.Run(ctx, "tenders-wa-gov-au/search-tenders", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/tenders-wa-gov-au/search-tenders` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dcsp` | string |  | Delivering Community Services in Partnership policy filter.  |
| `type` | string |  | Request type, form values.  |
| `match` | string |  | exact: the keywords as one phrase (form value exactMatch); any: any of the words (anyWord).  |
| `state` | string |  | Request state, using the form's own values (Open = Current, Early Advice = Future, NoOffsReceived = No Offers Received, AllOffsDeclined = All Offers Declined).  |
| `title` | string |  | Title filter (form field tenderTitle).  |
| `keywords` | string |  | Keyword(s), max 50 characters as the form allows. Matched over request number, title and description.  |
| `region_id` | number |  | Region id from lookups(regions), e.g. 7 = Perth Metropolitan; -1 or omitted = any.  |
| `work_type` | string |  | goods = Goods & Services, works = Works.  |
| `unspsc_codes` | array |  | Up to three UNSPSC codes (form fields unspscCode1..3).  |
| `tender_number` | string |  | Request number filter (form field tenderCode).  |
| `awarded_date_to` | string |  | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `closing_date_to` | string |  | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `opening_date_to` | string |  | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `awarded_date_from` | string |  | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `closing_date_from` | string |  | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `opening_date_from` | string |  | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$.  |
| `issuing_business_id` | number |  | Issuing agency id from lookups(issuing_agencies); -1 or omitted = any.  |
| `public_authority_id` | number |  | Public authority id from lookups(public_authorities); -1 or omitted = any.  |
| `aboriginal_participation` | string |  | Aboriginal Procurement Policy participation filter (form field app).  |
| `pre_qualification_level_id` | number |  | Builder pre-qualification level id from lookups(pre_qualification_levels); -1 or omitted = any.  |

## Details

This API searches Western Australian government tenders matching specific criteria such as keywords, request status, dates, and classifications. All parameters are optional, allowing users to query by agency IDs, region IDs, UNSPSC codes, or specific date ranges. It returns a single list of matching tenders along with metadata about the applied search query.

### Use cases

- Search open tenders for specific services or goods such as cleaning or IT hardware.
- Monitor active and upcoming procurement requests issued by specific Western Australian public authorities.
- Filter opportunities by geographic region, such as Perth Metropolitan, and builder pre-qualification levels.
- Track closing dates for tender opportunities within a specific date range.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/tenders-wa-gov-au/search-tenders" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `aboriginal_participation` | string | No | Aboriginal Procurement Policy participation filter (form field app). |
| `awarded_date_from` | string | No | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `awarded_date_to` | string | No | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `closing_date_from` | string | No | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `closing_date_to` | string | No | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `dcsp` | string | No | Delivering Community Services in Partnership policy filter. |
| `issuing_business_id` | number | No | Issuing agency id from lookups(issuing_agencies); -1 or omitted = any. |
| `keywords` | string | No | Keyword(s), max 50 characters as the form allows. Matched over request number, title and description. |
| `match` | string | No | exact: the keywords as one phrase (form value exactMatch); any: any of the words (anyWord). |
| `opening_date_from` | string | No | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `opening_date_to` | string | No | dd/MM/yyyy Pattern: ^[0-9]{2}/[0-9]{2}/[0-9]{4}$. |
| `pre_qualification_level_id` | number | No | Builder pre-qualification level id from lookups(pre_qualification_levels); -1 or omitted = any. |
| `public_authority_id` | number | No | Public authority id from lookups(public_authorities); -1 or omitted = any. |
| `region_id` | number | No | Region id from lookups(regions), e.g. 7 = Perth Metropolitan; -1 or omitted = any. |
| `state` | string | No | Request state, using the form's own values (Open = Current, Early Advice = Future, NoOffsReceived = No Offers Received, AllOffsDeclined = All Offers Declined). |
| `tender_number` | string | No | Request number filter (form field tenderCode). |
| `title` | string | No | Title filter (form field tenderTitle). |
| `type` | string | No | Request type, form values. |
| `unspsc_codes` | array<string> | No | Up to three UNSPSC codes (form fields unspscCode1..3). |
| `work_type` | string | No | goods = Goods & Services, works = Works. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 34,
  "observed_at_ms": 1798441920651,
  "query": {
    "anyWord": "exactMatch",
    "app": "2",
    "dcsp": "2",
    "issuingBusinessId": "-1",
    "preQualificationLevelId": "-1",
    "publicAuthorityId": "-1",
    "regionId": "-1",
    "state": "Open",
    "type": "Any",
    "workType": "any"
  },
  "tenders": [
    {
      "briefing_mandatory": false,
      "category": "Education and Training Services",
      "date_iso": "2027-12-31T14:30:00+08:00",
      "date_label": "closing",
      "date_text": "31 Dec, 2027 2:30 PM",
      "flags": [],
      "has_documents": true,
      "issued_by": "Demonstration Agency",
      "notes": [],
      "request_type": "Tender",
      "state": "Current",
      "tender_id": "67609",
      "tender_number": "DEMOTENDER",
      "title": "DEMONSTRATION TENDER - Practice Downloading Specification Documents and Uploading an Electronic Tender Lodgement (ETL)",
      "unspsc": [
        {
          "name": "Procurement or supply chain training",
          "percent": 100
        }
      ],
      "url": "https://www.tenders.wa.gov.au/watenders/tender/display/tender-details.action?id=67609&action=display-tender-details"
    }
  ],
  "truncated": true,
  "url": "https://www.tenders.wa.gov.au/watenders/tender/search/tender-search.action?noreset=yes&action=do-advanced-tender-search"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The total number of tender records returned in the response array. |
| `observed_at_ms` | The Unix timestamp in milliseconds indicating when the search was executed. |
| `truncated` | A boolean indicating whether the search results exceeded the system limit and were cut off. |
| `tenders[].tender_id` | The internal numeric identifier for the tender used on Tenders WA. |
| `tenders[].tender_number` | The official reference or procurement code assigned to the tender. |
| `tenders[].title` | The descriptive title of the tender opportunity. |
| `tenders[].state` | The current status of the tender, such as Current, Closed, or Awarded. |
| `tenders[].date_iso` | The relevant event timestamp formatted as an ISO 8601 string with an offset. |
| `tenders[].date_label` | The description of what date_iso represents, such as closing. |
| `tenders[].briefing_mandatory` | Indicates whether supplier attendance at a briefing session is compulsory. |

### Notes

- Lookup values for fields such as public_authority_id, issuing_business_id, region_id, and pre_qualification_level_id can be retrieved using [tenders-wa-gov-au/lookups](lookups.md).
- Dates must be supplied in dd/MM/yyyy format, and keywords are limited to 50 characters maximum.
- All matching results are returned in a single batch with no pagination; when `truncated` is true, narrow the search parameters to retrieve omitted records.
- Individual tender details can be inspected directly using [tenders-wa-gov-au/get-tender](get-tender.md) with the returned `tender_id`.
- Data comes from Tenders WA (tenders.wa.gov.au) and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/tenders-wa-gov-au/search-tenders.json`](../../../catalog/models/tenders-wa-gov-au/search-tenders.json) · Store page: https://www.sandbase.ai/model/tenders-wa-gov-au/search-tenders
