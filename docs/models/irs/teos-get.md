# IRS Teos Get API: pricing, parameters and code examples

`irs/teos-get` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Fteos-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Check a charity's deductibility status and code, revocation and reinstatement dates, or list its filed 990-series returns with PDF links.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fteos-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fteos-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/teos-get", "ein": "922860624"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/teos-get', {'ein': '922860624'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/teos-get", {
  "ein": "922860624"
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
	result, err := c.Run(ctx, "irs/teos-get", sandbase.Params{
		"ein": "922860624",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/teos-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `ein` | string | yes | EIN, nine digits with or without the hyphen. Pattern: ^[0-9]{2}-?[0-9]{7}$.  |
| `databases` | array |  | Restrict the details calls; default: every database the EIN appears in.  |

## Details

This API retrieves records for a single organization from the IRS Tax Exempt Organization Search (TEOS) system using its Employer Identification Number (EIN). It queries all relevant TEOS databases or a user-defined subset, returning deductibility data, automatic revocation status, determination letters, Form 990-N e-Postcards, and links to filed return PDFs. An EIN that does not appear in any TEOS database returns a not_found error.

### Use cases

- Verify whether an organization is eligible to receive tax-deductible contributions using its Publication 78 record and deductibility code.
- Check whether an organization's tax-exempt status was automatically revoked for failure to file annual returns.
- Download PDF copies of filed Form 990-series returns directly from official IRS document URLs.
- Review historical Form 990-N e-Postcard filings, including reported officer names and mailing addresses.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/teos-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"ein": "922860624"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `databases` | array<string> | No | Restrict the details calls; default: every database the EIN appears in. |
| `ein` | string | Yes | EIN, nine digits with or without the hyphen. Pattern: ^[0-9]{2}-?[0-9]{7}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "city": "Lancaster",
  "country": "US",
  "databases": [
    "pub78"
  ],
  "databases_fetched": [
    "pub78"
  ],
  "dba": null,
  "detail_url": "https://apps.irs.gov/app/eos/details/?ein=922860624",
  "determination_letters": [
    {
      "ALL_NAMES": "antelope valley boots on the ground alliance",
      "DETERMINATIONLETTERS_ID": 1285033,
      "EIN": "922860624",
      "ORG_CITY": null,
      "ORG_CITY_LOWER": null,
      "ORG_COUNTRY_ABBR": "US",
      "ORG_NAME": "ANTELOPE VALLEY BOOTS ON THE GROUND ALLIANCE",
      "ORG_STATE_ABBR": null,
      "REPLICATED": "F",
      "STATICFILEPATH": "/pub/epostcard/dl/FinalLetter_92-2860624_ANTELOPEVALLEYBOOTSONTHEGROUNDALLIANCE_04272023_00.pdf",
      "TIMESTAMP": "2023-06-14T05:08:31.000Z"
    }
  ],
  "ein": "922860624",
  "ein_formatted": "92-2860624",
  "epostcard": [
    {
      "ALL_NAMES": "antelope valley boots on the ground alliance",
      "DBA1": null,
      "DBA2": null,
      "DBA3": null,
      "EIN": "922860624",
      "EPOSTCARD_ID": 10301906,
      "EXTRACT_OBJ_ID": "202620789348903617",
      "OFFICER_ADDRESS": {
        "ADDRESS_ID": 20501313,
        "CITY": "LANCASTER",
        "COUNTRY_ABBR": "US",
        "LINE1": "626 W LANCASTER BLVD",
        "LINE2": "69",
        "POSTAL_CODE": "93534",
        "PROVINCE_STATE": null,
        "REPLICATED": "F",
        "STATE_ABBR": "CA",
        "TIMESTAMP": "2026-03-23T06:41:15.000Z"
      },
      "OFFICER_ADDRESS_ID": 20501313,
      "OFFICER_NAME": "Alejandro Castillo",
      "OFFICER_TYPE": "P",
      "ORG_ADDRESS": {
        "ADDRESS_ID": 20501312,
        "CITY": "LANCASTER",
        "COUNTRY_ABBR": "US",
        "LINE1": "626 W LANCASTER BLVD 69",
        "LINE2": "",
        "POSTAL_CODE": "93534",
        "PROVINCE_STATE": null,
        "REPLICATED": "F",
        "STATE_ABBR": "CA",
        "TIMESTAMP": "2026-03-23T06:41:15.000Z"
      },
      "ORG_ADDRESS_ID": 20501312,
      "ORG_CITY": "LANCASTER",
      "ORG_CITY_LOWER": "lancaster",
      "ORG_COUNTRY_ABBR": "US",
      "ORG_NAME": "Antelope Valley Boots on the Ground Alliance",
      "ORG_STATE_ABBR": "CA",
      "ORG_ZIP_CODE": "93534",
      "REPLICATED": "F",
      "TAX_PERIOD_BEGIN": "2025-01-01T00:00:00.000Z",
      "TAX_PERIOD_END": "2025-12-31T00:00:00.000Z",
      "TAX_YEAR": "2025",
      "TERMINATED": "F",
      "TIMESTAMP": "2026-03-23T06:41:15.000Z",
      "TRANSMISSION_ID": "990N-WKL-26:03:22:15:00:15",
      "UNDER_50K": "T",
      "WEBSITE_URL": null
    }
  ],
  "name": "Antelope Valley Boots on the Ground Alliance",
  "pub78": {
    "city": "Lancaster",
    "country": "United States",
    "date_limit": null,
    "deductibility_code": "PC",
    "deductibility_limitation": null,
    "id": 1291774,
    "name": "Antelope Valley Boots on the Ground Alliance",
    "state": "CA"
  },
  "retrieved_at": "2026-12-28T06:58:17Z",
  "returns": [
    {
      "city": null,
      "country": "US",
      "ein": "922860624",
      "filing_type": "E",
      "id": 6341500,
      "org_name": "ANTELOPE VALLEY BOOTS ON THE GROUND ALLIANCE",
      "pdf_url": "https://apps.irs.gov/pub/epostcard/cor/922860624_202512_990EZ_2026092224682941.pdf",
      "posted_at": "2026-12-17T02:31:50.000Z",
      "return_type": "990EZ",
      "state": null,
      "tax_period": "202512"
    }
  ],
  "revocations": [],
  "search_url": "https://apps.irs.gov/teos/searchAll/ein?ein=922860624&rows=25&page=0&sortBy=name&flow=asc",
  "state": "CA"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `ein_formatted` | The organization's nine-digit Employer Identification Number formatted with a hyphen as XX-XXXXXXX. |
| `databases_fetched[]` | The list of TEOS databases successfully queried for this EIN. |
| `pub78.deductibility_code` | The IRS deductibility limitation code indicating the type of exempt organization and contribution limits (for example, 'PC' for public charity). |
| `determination_letters[].STATICFILEPATH` | Relative file path to the organization's official IRS exemption determination letter PDF. |
| `epostcard[].TAX_YEAR` | The calendar or fiscal tax year for which the Form 990-N e-Postcard was submitted. |
| `epostcard[].OFFICER_NAME` | Full name of the primary officer reported on the Form 990-N e-Postcard. |
| `returns[].pdf_url` | Direct HTTPS URL to the scanned PDF image of the filed Form 990-series tax return. |
| `returns[].return_type` | The specific IRS form type submitted by the organization, such as '990EZ' or '990'. |
| `retrieved_at` | ISO 8601 UTC timestamp indicating when the data was retrieved from the IRS records. |

### Notes

- The `ein` parameter accepts standard nine-digit numbers either unformatted or with a hyphen matching the pattern `^[0-9]{2}-?[0-9]{7}$`.
- Set the optional `databases` array parameter (such as `["pub78"]`) to limit lookup to specific databases; omitting it queries every database where the EIN appears.
- If an EIN is found in some databases but not others, the missing datasets are returned as empty arrays rather than null values.
- To find an organization's EIN by name or location before fetching details, use [irs/teos-search](teos-search.md).
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/teos-get.json`](../../../catalog/models/irs/teos-get.json) · Store page: https://www.sandbase.ai/model/irs/teos-get
