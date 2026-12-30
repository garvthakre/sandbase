# European Medicines Agency Opinions API: pricing, parameters and code examples

`ema-europa-eu/opinions` · data API · European Medicines Agency · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/european-medicines-agency.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=ema-europa-eu%2Fopinions#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Search the outcomes of EMA's scientific committees on centralised applications: CHMP (human) and CVMP (veterinary) opinions on new marketing authorisations and on changes to authorised medicines, plus withdrawn…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Fopinions#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=ema-europa-eu%2Fopinions#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "ema-europa-eu/opinions"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('ema-europa-eu/opinions', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("ema-europa-eu/opinions", {});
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
	result, err := c.Run(ctx, "ema-europa-eu/opinions", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/ema-europa-eu/opinions` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Limit.  |
| `query` | string |  | Words that must all appear, case-insensitive, in the medicine name, product number, INN, active substance, therapeutic area, ATC code or applicant, e.g. lecanemab.  |
| `cursor` | string |  | next_cursor from a previous page with the same filters. Pattern: ^[0-9]{1,6}$.  |
| `date_to` | string |  | Opinion or withdrawal on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `outcome` | string |  | Outcome.  |
| `pending` | boolean |  | true: only initial opinions awaiting the European Commission decision or under re-examination.  |
| `category` | string |  | Category.  |
| `date_from` | string |  | Opinion or withdrawal on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `procedure` | string |  | Procedure.  |
| `ema_product_number` | string |  | Only this medicine, e.g. EMEA/H/C/005966. Pattern: ^EMEA/[HV]/C/[0-9]{6}$.  |

## Details

This API returns European Medicines Agency (EMA) scientific committee outcomes from CHMP (human) and CVMP (veterinary) on centralised medicine applications, variations, and withdrawals. Results are returned in reverse chronological order and can be filtered by date range, procedure, outcome status, product number, or text query. It also allows isolating pending opinions that are awaiting European Commission decisions or undergoing re-examination.

### Use cases

- Track new positive or negative marketing authorization recommendations for human and veterinary medicines.
- Monitor pending regulatory decisions currently awaiting formal European Commission approval.
- Audit post-authorization variation decisions and label changes for existing centralized medicines.
- Search historical application withdrawals and rejections across specific therapeutic areas or active substances.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/ema-europa-eu/opinions" \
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
| `date_from` | string | No | Opinion or withdrawal on or after this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `date_to` | string | No | Opinion or withdrawal on or before this date, YYYY-MM-DD. Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `ema_product_number` | string | No | Only this medicine, e.g. EMEA/H/C/005966. Pattern: ^EMEA/[HV]/C/[0-9]{6}$. |
| `limit` | number | No | Limit. |
| `outcome` | string | No | Outcome. |
| `pending` | boolean | No | true: only initial opinions awaiting the European Commission decision or under re-examination. |
| `procedure` | string | No | Procedure. |
| `query` | string | No | Words that must all appear, case-insensitive, in the medicine name, product number, INN, active substance, therapeutic area, ATC code or applicant, e.g. lecanemab. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "license": {
    "attribution": "Source: European Medicines Agency (EMA), https://www.ema.europa.eu. Reproduced under EMA's legal notice, which requires EMA to be acknowledged as the source:...",
    "name": "EMA legal notice",
    "url": "https://www.ema.europa.eu/en/about-us/about-website/legal-notice"
  },
  "next_cursor": "10",
  "observed_at_ms": 1798473308926,
  "post_authorisation_source_url": "https://www.ema.europa.eu/en/documents/report/medicines-output-post_authorisation_json-report_en.json",
  "records": [
    {
      "active_substance": "gadoquatrane",
      "applicant_or_holder": "Bayer AG",
      "atc_code": "V08CA",
      "category": "Human",
      "committee": "CHMP",
      "date": "2026-12-10",
      "ema_product_number": "EMEA/H/C/006443",
      "flags": [],
      "inn": "gadoquatrane",
      "marketing_authorisation_date": null,
      "medicine_status": "Opinion",
      "name_of_medicine": "Ambelvist",
      "outcome": "positive",
      "pending": true,
      "procedure": "initial",
      "source_url": "https://www.ema.europa.eu/en/medicines/human/EPAR/ambelvist",
      "therapeutic_area": "Magnetic Resonance Imaging"
    }
  ],
  "source_updated_at": "2026-12-28T06:01:31Z",
  "source_url": "https://www.ema.europa.eu/en/documents/report/medicines-output-medicines_json-report_en.json",
  "total_matching": 1969
}
```

### Response fields

| Field | Meaning |
|---|---|
| `next_cursor` | Pagination token to provide in the cursor parameter of the next request to fetch subsequent results. |
| `total_matching` | Total count of records that satisfy the applied filter parameters. |
| `records[].ema_product_number` | Official EMA identifier for the medicine, formatted as EMEA/H/C/XXXXXX or EMEA/V/C/XXXXXX. |
| `records[].name_of_medicine` | Commercial or proprietary brand name of the medicine. |
| `records[].active_substance` | Active chemical or biological substance present in the medicine. |
| `records[].outcome` | Regulatory outcome decided by the committee, such as positive or negative. |
| `records[].pending` | Boolean indicating if the initial opinion is awaiting European Commission ratification or under re-examination, or null for completed procedures. |
| `records[].procedure` | Type of application procedure, such as initial authorization or post_authorisation variation. |
| `records[].flags[]` | Special regulatory designations attached to the product, such as orphan, additional_monitoring, or conditional_approval. |
| `records[].date` | Date the committee opinion or withdrawal occurred, formatted as YYYY-MM-DD. |

### Notes

- Filter by dates using the YYYY-MM-DD format in date_from and date_to.
- Pagination is handled via limit and cursor, passing the next_cursor string from the previous response.
- The query parameter evaluates search terms across product names, active substances, INNs, therapeutic areas, ATC codes, and applicants.
- For details on finalized authorizations and approved product characteristics, see [ema-europa-eu/medicines](medicines.md).
- Data comes from European Medicines Agency and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/ema-europa-eu/opinions.json`](../../../catalog/models/ema-europa-eu/opinions.json) · Store page: https://www.sandbase.ai/model/ema-europa-eu/opinions
