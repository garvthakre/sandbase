# European Medicines Agency Medicines API: pricing, parameters and code examples

`ema-europa-eu/medicines` · data API · European Medicines Agency · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-medicines-agency.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ema-europa-eu%2Fmedicines#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search medicines evaluated through EMA's centralised procedure (EU EPAR medicine pages): name, EMA product number, status (Authorised, Withdrawn, Refused, ...), INN, active substance, ATC code, therapeutic area,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Fmedicines#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Fmedicines#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ema-europa-eu/medicines"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ema-europa-eu/medicines', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ema-europa-eu/medicines", {});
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
	result, err := c.Run(ctx, "ema-europa-eu/medicines", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ema-europa-eu/medicines` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Words that must all appear, case-insensitive, in the medicine name, product number, INN, active substance, therapeutic area, ATC code or marketing authorisation holder, e.g. natalizumab.  |
| `cursor` | string |  | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$.  |
| `status` | string |  | Exact medicine_status, case-insensitive, e.g. Authorised, Withdrawn, Refused, Lapsed, Expired, Revoked, Opinion, Application withdrawn.  |
| `category` | string |  | Category.  |
| `ema_product_number` | string |  | Exact EMA product number, e.g. EMEA/H/C/000603. No match is not_found. Pattern: ^EMEA/[HV]/C/[0-9]{6}$.  |

## Details

This API returns European Medicines Agency (EMA) centralized procedure evaluation records, including product names, active substances, marketing authorization holders, ATC codes, and regulatory status flags. You can query records by text search, filter by category or medicine status, or look up a specific medicine using its EMA product number. Results include procedural dates and classifications such as orphan, biosimilar, and conditional approval designations.

### Use cases

- Look up the current regulatory authorization status and approval dates for a pharmaceutical product.
- Search for evaluated human or veterinary medicines by active substance or Anatomical Therapeutic Chemical (ATC) code.
- Identify medicines classified as orphan drugs, biosimilars, generics, or those granted conditional approval.
- Monitor withdrawn, refused, or suspended marketing authorizations across therapeutic areas.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ema-europa-eu/medicines" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `category` | string | No | Category. |
| `cursor` | string | No | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$. |
| `ema_product_number` | string | No | Exact EMA product number, e.g. EMEA/H/C/000603. No match is not_found. Pattern: ^EMEA/[HV]/C/[0-9]{6}$. |
| `limit` | number | No | Limit. |
| `query` | string | No | Words that must all appear, case-insensitive, in the medicine name, product number, INN, active substance, therapeutic area, ATC code or marketing authorisation holder, e.g. natalizumab. |
| `status` | string | No | Exact medicine_status, case-insensitive, e.g. Authorised, Withdrawn, Refused, Lapsed, Expired, Revoked, Opinion, Application withdrawn. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "attribution": "Source: European Medicines Agency (EMA), https://www.ema.europa.eu. Reproduced under EMA's legal notice, which requires EMA to be acknowledged as the source:...",
  "data_timestamp": "2026-12-28T06:01:31Z",
  "dataset_records": 2778,
  "next_cursor": "10",
  "observed_at_ms": 1798473308898,
  "records": [
    {
      "data": {
        "accelerated_assessment": "No",
        "active_substance": "arcitumomab",
        "additional_monitoring": "No",
        "advanced_therapy": "No",
        "atc_code_human": "V09IA01",
        "atcvet_code_veterinary": "",
        "biosimilar": "No",
        "category": "Human",
        "conditional_approval": "No",
        "ema_product_number": "EMEA/H/C/000041",
        "european_commission_decision_date": "26/09/2005",
        "exceptional_circumstances": "No",
        "first_published_date": "26/09/2005",
        "generic": "No",
        "international_non_proprietary_name_common_name": "arcitumomab",
        "last_updated_date": "16/11/2005",
        "latest_procedure_affecting_product_information": "",
        "marketing_authorisation_date": "04/10/1996",
        "marketing_authorisation_developer_applicant_holder": "Immunomedics GmbH",
        "medicine_status": "Withdrawn",
        "medicine_url": "https://www.ema.europa.eu/en/medicines/human/EPAR/cea-scan",
        "name_of_medicine": "CEA-Scan",
        "opinion_adopted_date": "",
        "opinion_status": "",
        "orphan_medicine": "No",
        "patient_safety": "No",
        "pharmacotherapeutic_group_human": "Diagnostic radiopharmaceuticals",
        "pharmacotherapeutic_group_veterinary": "",
        "prime_priority_medicine": "No",
        "refusal_of_marketing_authorisation_date": "",
        "revision_number": "6",
        "species_veterinary": "",
        "start_of_evaluation_date": "",
        "start_of_rolling_review_date": "",
        "suspension_of_marketing_authorisation_date": "",
        "therapeutic_area_mesh": "Radionuclide Imaging;Colorectal Neoplasms",
        "withdrawal_expiry_revocation_lapse_of_marketing_authorisation_date": "27/09/2005",
        "withdrawal_of_application_date": ""
      },
      "ema_product_number": "EMEA/H/C/000041",
      "medicine_url": "https://www.ema.europa.eu/en/medicines/human/EPAR/cea-scan",
      "name_of_medicine": "CEA-Scan"
    }
  ],
  "source_url": "https://www.ema.europa.eu/en/documents/report/medicines-output-medicines_json-report_en.json",
  "total_matching": 2778,
  "withheld_fields": [
    "therapeutic_indication"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `total_matching` | Total count of records matching the query and filter parameters. |
| `next_cursor` | Numeric cursor string to pass into the cursor parameter to retrieve the next page of results. |
| `records[].ema_product_number` | Unique product identifier assigned by the EMA, formatted as EMEA/[H/V]/C/[0-9]{6}. |
| `records[].name_of_medicine` | Commercial or brand name of the evaluated medicine. |
| `records[].medicine_url` | Web link to the European Public Assessment Report (EPAR) page on the EMA website. |
| `records[].data.active_substance` | Active chemical or biological substance contained in the medicine. |
| `records[].data.atc_code_human` | Anatomical Therapeutic Chemical (ATC) classification code for human medicines. |
| `records[].data.medicine_status` | Current regulatory status of the product, such as Authorised, Withdrawn, or Refused. |
| `records[].data.marketing_authorisation_developer_applicant_holder` | Name of the company or organization holding or applying for the marketing authorization. |
| `records[].data.marketing_authorisation_date` | Date the marketing authorization was originally granted, in DD/MM/YYYY format. |

### Notes

- To retrieve a single record, set ema_product_number to an exact identifier matching the pattern ^EMEA/[HV]/C/[0-9]{6}$; invalid or missing identifiers return not_found.
- Results are paginated using the next_cursor value returned in the response alongside the limit parameter.
- Detailed therapeutic indications are intentionally withheld from results, as confirmed in the withheld_fields array.
- For designated rare disease treatments or scientific committee recommendations, refer to [ema-europa-eu/orphan-designations](orphan-designations.md) and [ema-europa-eu/opinions](opinions.md).
- Data comes from European Medicines Agency and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ema-europa-eu/medicines.json`](../../../catalog/models/ema-europa-eu/medicines.json) · Store page: https://www.sandbase.ai/model/ema-europa-eu/medicines
