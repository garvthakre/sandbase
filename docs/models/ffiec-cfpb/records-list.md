# FFIEC HMDA Data Browser Records List API: pricing, parameters and code examples

`ffiec-cfpb/records-list` · data API · FFIEC HMDA Data Browser · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/ffiec-hmda-data-browser.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ffiec-cfpb%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The full current list for a segment.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ffiec-cfpb%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ffiec-cfpb%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ffiec-cfpb/records-list", "year": "2024"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ffiec-cfpb/records-list', {'year': '2024'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ffiec-cfpb/records-list", {
  "year": "2024"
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
	result, err := c.Run(ctx, "ffiec-cfpb/records-list", sandbase.Params{
		"year": "2024",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ffiec-cfpb/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `lei` | string |  | Twenty-character Legal Entity Identifier of the filer (`leis` parameter; CSV column lei). Pattern: ^[A-Za-z0-9]{20}$.  |
| `year` | string | yes | HMDA activity year. The Data Browser serves 2018 onward (prod-config dataBrowserYears); one year per call.  |
| `msamd` | string |  | Five-digit MSA/MD code (`msamds` parameter; CSV column derived_msa-md), e.g. 16984. Pattern: ^[0-9]{5}$.  |
| `state` | string |  | Two-letter USPS state or territory code as the API's `states` parameter takes it (WY, CA, PR, GU, VI, AS, MP, DC). Pattern: ^[A-Za-z]{2}$.  |
| `county` | string |  | Five-digit county FIPS code (`counties` parameter; CSV column county_code), e.g. 56021. Pattern: ^[0-9]{5}$.  |
| `filters` | object |  | Data filters passed through to the API as query parameters. The API requires at least one and accepts at most two (400 provide-two-or-less-filter-criteria otherwise); when none is given the program sends…  |
| `page_size` | number |  | Maximum rows per page. The Range window grows with it (about 512 bytes per requested row plus slack, at most 24 MiB); a page may hold fewer rows than requested when the window ends early, never more.  |
| `continuation` | string |  | Opaque cursor from the previous page's meta.page.next_cursor. It pins the cached file (year, vintage, file id, ETag, size) and the next byte offset and row number.  |

## Details

This API retrieves loan-level public Loan Application Register (LAR) records from the FFIEC HMDA Data Browser containing all 99 standard attributes. Requests require an activity year (2018 or later) paired with either a single geographic boundary (state, county FIPS, or MSA/MD code) or a filer Legal Entity Identifier (LEI). Results support optional data filters and deliver raw values exactly as reported, including explicit values like NA or Exempt.

### Use cases

- Download all annual loan-level mortgage application records for a specific state or county.
- Inspect the underwriting attributes, pricing metrics, and action outcomes for loans originated by a specific institution using its LEI.
- Isolate specific loan transactions by filtering data segments by action taken codes or loan types.
- Stream sequential batches of large annual HMDA dataset files into internal databases using cursor-based offsets.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ffiec-cfpb/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"state": "WY", "year": "2024"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `continuation` | string | No | Opaque cursor from the previous page's meta.page.next_cursor. It pins the cached file (year, vintage, file id, ETag, size) and the next byte offset and row number. |
| `county` | string | No | Five-digit county FIPS code (`counties` parameter; CSV column county_code), e.g. 56021. Pattern: ^[0-9]{5}$. |
| `filters` | object | No | Data filters passed through to the API as query parameters. The API requires at least one and accepts at most two (400 provide-two-or-less-filter-criteria otherwise); when none is given the program sends actions_taken=1,2,3,4,5,6,7,8 (every record). Values are the Data Browser's own codes or labels, comma-separated. |
| `lei` | string | No | Twenty-character Legal Entity Identifier of the filer (`leis` parameter; CSV column lei). Pattern: ^[A-Za-z0-9]{20}$. |
| `msamd` | string | No | Five-digit MSA/MD code (`msamds` parameter; CSV column derived_msa-md), e.g. 16984. Pattern: ^[0-9]{5}$. |
| `page_size` | number | No | Maximum rows per page. The Range window grows with it (about 512 bytes per requested row plus slack, at most 24 MiB); a page may hold fewer rows than requested when the window ends early, never more. |
| `state` | string | No | Two-letter USPS state or territory code as the API's `states` parameter takes it (WY, CA, PR, GU, VI, AS, MP, DC). Pattern: ^[A-Za-z]{2}$. |
| `year` | string | Yes | HMDA activity year. The Data Browser serves 2018 onward (prod-config dataBrowserYears); one year per call. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 500,
  "etag": "dd933af6e546c7209798b2c69744c152-2",
  "file_id": "d2e1a25925acad45175e4bb33c881f0a",
  "file_url": "https://files.ffiec.cfpb.gov/data-browser/datasets/2024/filtered-queries/one-year/d2e1a25925acad45175e4bb33c881f0a.csv",
  "filters": {
    "actions_taken": "1,2,3,4,5,6,7,8"
  },
  "first_line": 1,
  "geography_kind": "state",
  "geography_value": "WY",
  "has_more": true,
  "lei": null,
  "next_offset": 189071,
  "observed_at_ms": 1798476848387,
  "offset": 0,
  "publication_id": "hmda:2024:one-year:d2e1a25925acad45175e4bb33c881f0a:dd933af6e546c7209798b2c69744c152-2",
  "records": [
    {
      "action_taken": "1",
      "activity_year": "2024",
      "applicant_age": "35-44",
      "byte_offset": 1947,
      "census_tract": "56043000302",
      "county_code": "56043",
      "debt_to_income_ratio": "49",
      "denial_reason-1": "10",
      "derived_dwelling_category": "Single Family (1-4 Units):Site-Built",
      "derived_ethnicity": "Not Hispanic or Latino",
      "derived_loan_product_type": "FHA:First Lien",
      "derived_msa-md": "99999",
      "derived_race": "White",
      "derived_sex": "Male",
      "extra": {
        "applicant_age_above_62": "No",
        "applicant_credit_score_type": "1",
        "applicant_ethnicity-1": "2",
        "applicant_ethnicity-2": "",
        "applicant_ethnicity-3": "",
        "applicant_ethnicity-4": "",
        "applicant_ethnicity-5": "",
        "applicant_ethnicity_observed": "2",
        "applicant_race-1": "5",
        "applicant_race-2": "",
        "applicant_race-3": "",
        "applicant_race-4": "",
        "applicant_race-5": "",
        "applicant_race_observed": "2",
        "applicant_sex": "1",
        "applicant_sex_observed": "2",
        "aus-1": "3",
        "aus-2": "",
        "aus-3": "",
        "aus-4": "",
        "aus-5": "",
        "balloon_payment": "2",
        "business_or_commercial_purpose": "2",
        "co-applicant_age": "9999",
        "co-applicant_age_above_62": "NA",
        "co-applicant_credit_score_type": "10",
        "co-applicant_ethnicity-1": "5",
        "co-applicant_ethnicity-2": "",
        "co-applicant_ethnicity-3": "",
        "co-applicant_ethnicity-4": "",
        "co-applicant_ethnicity-5": "",
        "co-applicant_ethnicity_observed": "4",
        "co-applicant_race-1": "8",
        "co-applicant_race-2": "",
        "co-applicant_race-3": "",
        "co-applicant_race-4": "",
        "co-applicant_race-5": "",
        "co-applicant_race_observed": "4",
        "co-applicant_sex": "5",
        "co-applicant_sex_observed": "4"
      },
      "ffiec_msa_md_median_family_income": "91800",
      "income": "83",
      "interest_rate": "5.750",
      "lei": "549300LYRWPSYPK6S325",
      "lien_status": "1",
      "line": 1,
      "loan_amount": "285000.0",
      "loan_purpose": "32",
      "loan_term": "360",
      "loan_to_value_ratio": "75.00000",
      "loan_type": "2",
      "occupancy_type": "1",
      "property_value": "375000",
      "publication_id": "hmda:2024:one-year:d2e1a25925acad45175e4bb33c881f0a:dd933af6e546c7209798b2c69744c152-2",
      "rate_spread": "-0.393",
      "retrieved_at": "2026-12-28T16:54:08Z",
      "source_record_id": "hmda:2024:one-year:state-WY:1:d2e1a25925acad45175e4bb33c881f0a:1947",
      "source_url": "https://files.ffiec.cfpb.gov/data-browser/datasets/2024/filtered-queries/one-year/d2e1a25925acad45175e4bb33c881f0a.csv#L1",
      "state_code": "WY",
      "total_loan_costs": "17460.24",
      "total_units": "1",
      "tract_population": "2207",
      "tract_to_msa_income_percentage": "90"
    }
  ],
  "retrieved_at": "2026-12-28T16:54:08Z",
  "size_bytes": 8003144,
  "source_url": "https://ffiec.cfpb.gov/data-browser/data/2024?category=states&items=WY&actions_taken=1,2,3,4,5,6,7,8",
  "vintage": "one-year",
  "year": "2024"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of loan records returned in the current response page. |
| `has_more` | Boolean flag indicating whether additional records remain to be fetched in the dataset. |
| `next_offset` | The byte offset marking the starting position for the next page read from the source file. |
| `publication_id` | A composite identifier pinning the dataset by year, period, file ID, and ETag. |
| `records[].lei` | The 20-character Legal Entity Identifier representing the financial institution that reported the loan. |
| `records[].action_taken` | The numeric code representing the final disposition of the application, such as loan origination or denial. |
| `records[].loan_amount` | The requested or approved principal loan amount as a numeric string in US dollars. |
| `records[].property_value` | The total appraised or assessed property value in US dollars, or NA if not applicable. |
| `records[].interest_rate` | The annual percentage interest rate associated with the loan application as a string. |
| `records[].extra` | A nested object containing supplemental applicant demographics, automated underwriting system codes, and census tract housing indicators. |

### Notes

- Queries require `year` alongside exactly one boundary parameter: `state` (two-letter code), `county` (five-digit FIPS), `msamd` (five-digit code), or `lei` (20-character identifier).
- Pagination uses opaque cursors passed into the `continuation` parameter; if a dataset updates mid-stream, subsequent requests fail with `publication_changed` rather than returning mismatched data.
- The `filters` parameter accepts up to two criteria using standard Data Browser values; if omitted, the API defaults to all action codes (`1,2,3,4,5,6,7,8`).
- To retrieve institution details for the LEIs found in these records, use the [ffiec-cfpb/filers](filers.md) API, or check [ffiec-cfpb/aggregations](aggregations.md) for summary statistics.
- Data comes from FFIEC HMDA Data Browser and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ffiec-cfpb/records-list.json`](../../../catalog/models/ffiec-cfpb/records-list.json) · Store page: https://www.sandbase.ai/model/ffiec-cfpb/records-list
