# FCC Equipment Authorization Search Authorizations API: pricing, parameters and code examples

`apps-fcc/search-authorizations` · data API · FCC Equipment Authorization · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc-equipment-authorization.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-fcc%2Fsearch-authorizations#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

To find FCC equipment authorization filings by grantee, applicant, date range or technical filters; use lookup_fcc_id for one exact FCC ID.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Fsearch-authorizations#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Fsearch-authorizations#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-fcc/search-authorizations", "grantee_code": "IPH"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-fcc/search-authorizations', {'grantee_code': 'IPH'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-fcc/search-authorizations", {
  "grantee_code": "IPH"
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
	result, err := c.Run(ctx, "apps-fcc/search-authorizations", sandbase.Params{
		"grantee_code": "IPH",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-fcc/search-authorizations` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Continuation from a previous page (meta.page.next_cursor): the site's 1-based FromRec offset of the next page.  |
| `tcb_code` | string |  | Telecommunication Certification Body code, e.g. US0101.  |
| `page_size` | number |  | Rows per page (the form's show_records; 500 accepted by the site).  |
| `tcb_scope` | string |  | TCB scope code A1..A4, B1..B4. Pattern: ^[AB][1-4]$.  |
| `rule_parts` | array |  | Up to 3 FCC rule parts as the form lists them (e.g. 15C, 22H, 90).  |
| `grantee_code` | string |  | Grantee code (3 or 5 characters), e.g. IPH.  |
| `modular_type` | string |  | 1 single modular, 2 limited single modular, 3 split modular, 4 limited split modular approval.  |
| `product_code` | string |  | Product code (the FCC ID after the grantee code, hyphen included), up to 14 characters; prefix match unless product_exact_match.  |
| `applicant_name` | string |  | Applicant / grantee name (the site matches a prefix).  |
| `equipment_class` | string |  | Numeric equipment class code from the site's search form select (e.g. 103 = DTS Digital Transmission System). Pattern: ^[0-9]{1,4}$.  |
| `application_status` | string |  | granted (default: all granted statuses), all (grants, dismissals and denials), GI (grant issued), IP (permissive change issued), IM (modification of FCC ID issued), DM (dismissed), DN (denied).  |
| `application_purpose` | string |  | I = Change in FCC ID, P = Class II Permissive Change, S = Class III Permissive Change, O = Original Grant.  |
| `lower_frequency_mhz` | number |  | Lower frequency filter in MHz.  |
| `product_description` | string |  | Free-text product description filter.  |
| `product_exact_match` | boolean |  | Match product_code exactly instead of as a prefix.  |
| `upper_frequency_mhz` | number |  | Upper frequency filter in MHz.  |
| `final_action_date_to` | string |  | Latest final action (grant) date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `final_action_date_from` | string |  | Earliest final action (grant) date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API searches FCC Equipment Authorization System filings using grantee codes, applicant names, date ranges, or technical parameters such as frequencies and equipment classes. It returns paginated rows containing filing metadata, frequency bands, and application identifiers. At least one search filter must be provided in the request.

### Use cases

- Monitor all new equipment authorization grants issued to a specific grantee code over a defined date range.
- Identify wireless devices certified to operate within specific lower and upper frequency thresholds.
- Track authorization filings assigned to specific Telecommunication Certification Bodies or modular approval types.
- Discover historical FCC IDs and their associated application IDs for detailed exhibit and grant retrieval.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-fcc/search-authorizations" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"grantee_code": "IPH"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `applicant_name` | string | No | Applicant / grantee name (the site matches a prefix). |
| `application_purpose` | string | No | I = Change in FCC ID, P = Class II Permissive Change, S = Class III Permissive Change, O = Original Grant. |
| `application_status` | string | No | granted (default: all granted statuses), all (grants, dismissals and denials), GI (grant issued), IP (permissive change issued), IM (modification of FCC ID issued), DM (dismissed), DN (denied). |
| `cursor` | string | No | Continuation from a previous page (meta.page.next_cursor): the site's 1-based FromRec offset of the next page. |
| `equipment_class` | string | No | Numeric equipment class code from the site's search form select (e.g. 103 = DTS Digital Transmission System). Pattern: ^[0-9]{1,4}$. |
| `final_action_date_from` | string | No | Earliest final action (grant) date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `final_action_date_to` | string | No | Latest final action (grant) date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `grantee_code` | string | No | Grantee code (3 or 5 characters), e.g. IPH. |
| `lower_frequency_mhz` | number | No | Lower frequency filter in MHz. |
| `modular_type` | string | No | 1 single modular, 2 limited single modular, 3 split modular, 4 limited split modular approval. |
| `page_size` | number | No | Rows per page (the form's show_records; 500 accepted by the site). |
| `product_code` | string | No | Product code (the FCC ID after the grantee code, hyphen included), up to 14 characters; prefix match unless product_exact_match. |
| `product_description` | string | No | Free-text product description filter. |
| `product_exact_match` | boolean | No | Match product_code exactly instead of as a prefix. |
| `rule_parts` | array<string> | No | Up to 3 FCC rule parts as the form lists them (e.g. 15C, 22H, 90). |
| `tcb_code` | string | No | Telecommunication Certification Body code, e.g. US0101. |
| `tcb_scope` | string | No | TCB scope code A1..A4, B1..B4. Pattern: ^[AB][1-4]$. |
| `upper_frequency_mhz` | number | No | Upper frequency filter in MHz. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "from_record": 1,
  "observed_at_ms": 1798442239686,
  "results": [
    {
      "address": null,
      "applicant_name": "Garmin International Inc",
      "application_id": "zhn+H2UNuBYZ9LiLlR9c5A==",
      "application_purpose": "Original Equipment",
      "city": "Olathe",
      "country": "United States",
      "fcc_id": "IPH-00228",
      "final_action_date": "1998-10-14",
      "grantee_code": "IPH",
      "lower_frequency_mhz": 824.01,
      "product_code": "-00228",
      "state": "KS",
      "upper_frequency_mhz": 848.97,
      "urls": {
        "correspondence": "https://apps.fcc.gov/oetcf/eas/reports/ViewCorrespondenceReport.cfm?calledFromFrame=N&RequestTimeout=500&application_id=zhn%2BH2UNuBYZ9LiLlR9c5A%3D%3D&fcc_id...",
        "exhibits": "https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=N&application_id=zhn%2BH2UNuBYZ9LiLlR9c5A%3D%3D...",
        "exhibits_summary": "https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Sum&calledFromFrame=N&RequestTimeout=500&application_id=zhn%2BH2UNuBYZ9LiLlR9c5A%3D%3D&fcc_...",
        "form_731_pdf": null,
        "grant": "https://apps.fcc.gov/oetcf/eas/reports/Eas731GrantForm.cfm?mode=COPY&RequestTimeout=500&application_id=zhn%2BH2UNuBYZ9LiLlR9c5A%3D%3D&fcc_id=IPH-00228"
      },
      "zip_code": "66062"
    }
  ],
  "source_url": "https://apps.fcc.gov/oetcf/eas/reports/GenericSearchResult.cfm?RequestTimeout=500",
  "to_record": 25,
  "total_count": 1947
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_count` | Total number of filing and frequency band records matching the query criteria. |
| `from_record` | One-based index of the first record returned in the current page. |
| `to_record` | One-based index of the last record returned in the current page. |
| `results[].application_id` | Opaque application identifier string used to fetch specific grants, exhibits, and details. |
| `results[].fcc_id` | Full FCC identifier, consisting of the grantee code and product code. |
| `results[].final_action_date` | Date the final action or grant was issued, formatted as YYYY-MM-DD. |
| `results[].lower_frequency_mhz` | Lower operating frequency bound for the certified band in megahertz (MHz). |
| `results[].upper_frequency_mhz` | Upper operating frequency bound for the certified band in megahertz (MHz). |
| `results[].urls.grant` | Direct URL to the FCC Form 731 grant documentation for the authorization. |
| `results[].urls.exhibits` | Direct URL to view submitted filing exhibits such as test reports and user manuals. |

### Notes

- A search that yields no matches returns a 200 response with `total_count` set to 0 and an empty `results` array.
- Results return one row per filing and frequency band combination; paginated navigation uses the `cursor` parameter mapped to the offset record number with `page_size` up to 500.
- Dates for `final_action_date_from` and `final_action_date_to` must follow the `YYYY-MM-DD` format.
- For querying a single known FCC identifier directly rather than searching, use [apps-fcc/lookup-fcc-id](lookup-fcc-id.md).
- Data comes from FCC Equipment Authorization and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-fcc/search-authorizations.json`](../../../catalog/models/apps-fcc/search-authorizations.json) · Store page: https://www.sandbase.ai/model/apps-fcc/search-authorizations
