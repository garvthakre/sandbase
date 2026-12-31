# FCC Equipment Authorization Filings by ID API: pricing, parameters and code examples

`apps-fcc/lookup-fcc-id` · data API · FCC Equipment Authorization · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fcc-equipment-authorization.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=apps-fcc%2Flookup-fcc-id#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

When you have an FCC ID (from a device label) and want its filings and their application_id for exhibits and grant detail.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Flookup-fcc-id#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=apps-fcc%2Flookup-fcc-id#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "apps-fcc/lookup-fcc-id", "fcc_id": "IPH-10A154"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('apps-fcc/lookup-fcc-id', {'fcc_id': 'IPH-10A154'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("apps-fcc/lookup-fcc-id", {
  "fcc_id": "IPH-10A154"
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
	result, err := c.Run(ctx, "apps-fcc/lookup-fcc-id", sandbase.Params{
		"fcc_id": "IPH-10A154",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/apps-fcc/lookup-fcc-id` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Continuation from a previous page (meta.page.next_cursor): the site's 1-based FromRec offset of the next page.  |
| `fcc_id` | string | yes | FCC ID: grantee code (3 characters, or 5 when it starts with 2) followed by the product code, hyphen included when the ID has one, e.g. IPH-10A154, BCG-E9187A, 2AAMI-XYZ1.  |
| `page_size` | number |  | Rows per page (the form's show_records; 500 accepted by the site).  |

## Details

This API retrieves all equipment authorization filings and frequency bands associated with a specific FCC ID. It requires an `fcc_id` string, which is split into a grantee code and product code to match all application statuses including grants, dismissals, and denials. The response provides application identifiers, applicant location details, operating frequency ranges, and direct links to official documents.

### Use cases

- Look up authorization history and compliance records using an FCC ID found on a hardware device label.
- Retrieve the `application_id` required to fetch detailed exhibits or test reports for a specific device.
- Verify the lower and upper operating frequency bands registered for a certified radio product.
- Access direct URLs to official FCC Form 731 filings, correspondence records, and grant certificates.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/apps-fcc/lookup-fcc-id" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"fcc_id": "IPH-10A154"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Continuation from a previous page (meta.page.next_cursor): the site's 1-based FromRec offset of the next page. |
| `fcc_id` | string | Yes | FCC ID: grantee code (3 characters, or 5 when it starts with 2) followed by the product code, hyphen included when the ID has one, e.g. IPH-10A154, BCG-E9187A, 2AAMI-XYZ1. |
| `page_size` | number | No | Rows per page (the form's show_records; 500 accepted by the site). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "fcc_id": "IPH-10A154",
  "filings": [
    {
      "address": null,
      "applicant_name": "Garmin International Inc",
      "application_id": "q1dhN6Wq1ePi3QQOGoeGRQ==",
      "application_purpose": "Original Equipment",
      "city": "Olathe",
      "country": "United States",
      "fcc_id": "IPH-10A154",
      "final_action_date": "2026-03-27",
      "grantee_code": "IPH",
      "lower_frequency_mhz": 2402,
      "product_code": "-10A154",
      "state": "KS",
      "upper_frequency_mhz": 2480,
      "urls": {
        "correspondence": "https://apps.fcc.gov/oetcf/eas/reports/ViewCorrespondenceReport.cfm?calledFromFrame=N&RequestTimeout=500&application_id=q1dhN6Wq1ePi3QQOGoeGRQ%3D%3D&fcc_id=I...",
        "exhibits": "https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Exhibits&RequestTimeout=500&calledFromFrame=N&application_id=q1dhN6Wq1ePi3QQOGoeGRQ%3D%3D&f...",
        "exhibits_summary": "https://apps.fcc.gov/oetcf/eas/reports/ViewExhibitReport.cfm?mode=Sum&calledFromFrame=N&RequestTimeout=500&application_id=q1dhN6Wq1ePi3QQOGoeGRQ%3D%3D&fcc_id...",
        "form_731_pdf": "https://apps.fcc.gov/tcb/GetTcb731Report.do?applicationId=q1dhN6Wq1ePi3QQOGoeGRQ%3D%3D&fcc_id=IPH-10A154",
        "grant": "https://apps.fcc.gov/oetcf/eas/reports/Eas731GrantForm.cfm?mode=COPY&RequestTimeout=500&application_id=q1dhN6Wq1ePi3QQOGoeGRQ%3D%3D&fcc_id=IPH-10A154"
      },
      "zip_code": "66062"
    }
  ],
  "from_record": 1,
  "grantee_code": "IPH",
  "observed_at_ms": 1798437081607,
  "product_code": "-10A154",
  "source_url": "https://apps.fcc.gov/oetcf/eas/reports/GenericSearchResult.cfm?RequestTimeout=500",
  "to_record": 2,
  "total_count": 2
}
```

### Response fields

| Field | Meaning |
|---|---|
| `fcc_id` | The full FCC identifier queried, consisting of the grantee code and product code. |
| `grantee_code` | The parsed grantee prefix, containing 3 characters or 5 characters when starting with the digit 2. |
| `product_code` | The parsed product code portion of the FCC ID, including any leading hyphen. |
| `total_count` | Total number of filing rows returned across all pages for the queried FCC ID. |
| `filings[].application_id` | Base64-encoded unique identifier for the specific equipment authorization application. |
| `filings[].applicant_name` | Legal name of the entity or manufacturer holding the equipment authorization. |
| `filings[].final_action_date` | Date of the final administrative decision on the filing in YYYY-MM-DD format. |
| `filings[].lower_frequency_mhz` | Bottom edge of the authorized operating frequency band in megahertz (MHz). |
| `filings[].upper_frequency_mhz` | Top edge of the authorized operating frequency band in megahertz (MHz). |
| `filings[].urls.exhibits` | Web link to view the associated test reports, user manuals, and technical exhibits. |

### Notes

- Each entry in the `filings` array represents a single (filing, frequency band) pair rather than a consolidated application.
- An FCC ID with no recorded filings returns a `not_found` result.
- Pagination is controlled using `page_size` (up to 500 rows) and resumed using the 1-based record offset in `cursor`.
- Use the returned `filings[].application_id` to retrieve complete documentation via [apps-fcc/get-application-exhibits](get-application-exhibits.md) or [apps-fcc/get-application-grant](get-application-grant.md).
- Data comes from FCC Equipment Authorization and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/apps-fcc/lookup-fcc-id.json`](../../../catalog/models/apps-fcc/lookup-fcc-id.json) · Store page: https://www.sandbase.ai/model/apps-fcc/lookup-fcc-id
