# Medicaid open data: SDUD and NADAC Drug Utilization Records Get API: pricing, parameters and code examples

`data-medicaid/drug-utilization-records-get` · data API · Medicaid open data: SDUD and NADAC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/medicaid-open-data-sdud-and-nadac.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-medicaid%2Fdrug-utilization-records-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Fetch or re-check a single row from a source_record_id produced by records_list.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-medicaid%2Fdrug-utilization-records-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-medicaid%2Fdrug-utilization-records-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-medicaid/drug-utilization-records-get", "dataset": "sdud", "id": "FFSU|AK|00002143380|2025|4", "year": 2025}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-medicaid/drug-utilization-records-get', {'dataset': 'sdud', 'id': 'FFSU|AK|00002143380|2025|4', 'year': 2025})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-medicaid/drug-utilization-records-get", {
  "dataset": "sdud",
  "id": "FFSU|AK|00002143380|2025|4",
  "year": 2025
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
	result, err := c.Run(ctx, "data-medicaid/drug-utilization-records-get", sandbase.Params{
		"dataset": "sdud",
		"id": "FFSU|AK|00002143380|2025|4",
		"year": 2025,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-medicaid/drug-utilization-records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `id` | string | yes | The natural key joined with `\|` (the record's source_record_id).  |
| `year` | number | yes | Calendar year of the dataset; resolved to its dataset id through the catalogue title.  |
| `dataset` | string | yes | sdud = State Drug Utilization Data (one dataset per year, 1991 onwards); nadac = NADAC (National Average Drug Acquisition Cost), one dataset per year, 2013 onwards.  |

## Details

This endpoint returns a single State Drug Utilization Data (SDUD) or National Average Drug Acquisition Cost (NADAC) record by its unique natural key. Requests require the target dataset name (`sdud` or `nadac`), the calendar year, and the pipe-delimited record identifier. It retrieves exact row-level details including reimbursement totals, prescription counts, and drug codes.

### Use cases

- Verify the latest reimbursement and unit counts for an SDUD record identified by a list query.
- Inspect state-level Medicaid prescription volume for a specific NDC in a given quarter.
- Look up a single historical NADAC pricing entry using its composite effective and as-of dates.
- Validate source data provenance using the original dataset identifier and source query URL.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-medicaid/drug-utilization-records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "sdud", "id": "FFSU|AK|00002143380|2025|4", "year": 2025}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | Yes | sdud = State Drug Utilization Data (one dataset per year, 1991 onwards); nadac = NADAC (National Average Drug Acquisition Cost), one dataset per year, 2013 onwards. |
| `id` | string | Yes | The natural key joined with `/` (the record's source_record_id). |
| `year` | number | Yes | Calendar year of the dataset; resolved to its dataset id through the catalogue title. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset": "sdud",
  "dataset_id": "158a1baa-5506-400a-8ec3-97756f0b0536",
  "distribution_id": "2fcec2c4-b2da-50f7-afc9-c947395e618f",
  "import_version": "1796663599",
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), State Drug Utilization Data (SDUD), data.medicaid.gov. Use does not imply CMS endorsement.",
    "name": "Public domain (U.S. Government work)",
    "url": "https://www.usa.gov/publicdomain/label/1.0/"
  },
  "modified": "2026-11-24T16:28:32+00:00",
  "observed_at_ms": 1798478807665,
  "publication_id": "158a1baa-5506-400a-8ec3-97756f0b0536:1796663599",
  "record": {
    "labeler_code": "00002",
    "medicaid_amount_reimbursed": 104889.56,
    "ndc": "00002143380",
    "non_medicaid_amount_reimbursed": 1839.62,
    "number_of_prescriptions": 113,
    "package_size": "80",
    "product_code": "1433",
    "product_name": "TRULICITY ",
    "publication_id": "158a1baa-5506-400a-8ec3-97756f0b0536:1796663599",
    "quarter": 4,
    "retrieved_at": "2026-12-28T17:26:47Z",
    "source_record_id": "FFSU|AK|00002143380|2025|4",
    "source_url": "https://data.medicaid.gov/api/1/datastore/query/158a1baa-5506-400a-8ec3-97756f0b0536/0?conditions%5B0%5D%5Bproperty%5D=utilization_type&conditions%5B0%5D%5Bv...",
    "state": "AK",
    "suppression_used": false,
    "total_amount_reimbursed": 106729.18,
    "units_reimbursed": 226,
    "utilization_type": "FFSU",
    "year": 2025
  },
  "retrieved_at": "2026-12-28T17:26:47Z",
  "source_url": "https://data.medicaid.gov/api/1/datastore/query/158a1baa-5506-400a-8ec3-97756f0b0536/0?conditions%5B0%5D%5Bproperty%5D=utilization_type&conditions%5B0%5D%5Bv...",
  "title": "State Drug Utilization Data 2025",
  "year": 2025
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset` | The code of the queried data collection, such as 'sdud' or 'nadac'. |
| `dataset_id` | The UUID identifying the underlying dataset publication. |
| `record.source_record_id` | The pipe-delimited natural key that uniquely identifies the row in the source datastore. |
| `record.ndc` | The 11-digit National Drug Code representing the labeler, product, and package size. |
| `record.product_name` | The proprietary or non-proprietary brand name of the drug product. |
| `record.number_of_prescriptions` | Total count of prescriptions filled for the drug during the specified quarter. |
| `record.total_amount_reimbursed` | Total reimbursement dollar amount, representing the sum of Medicaid and non-Medicaid payments. |
| `record.units_reimbursed` | The total number of drug units (e.g., tablets, milliliters) reimbursed. |
| `record.suppression_used` | Boolean indicating whether data suppression rules were applied to protect patient privacy. |
| `retrieved_at` | UTC timestamp in ISO 8601 format showing when the record was retrieved from the upstream datastore. |

### Notes

- The `id` parameter requires a pipe-separated natural key: `utilization_type|state|ndc|year|quarter` for SDUD or `ndc|effective_date|as_of_date` for NADAC.
- If no matching row exists for the specified natural key and year, the API returns a not found response.
- To discover valid record identifiers or browse records in bulk, use [data-medicaid/drug-utilization-records-list](drug-utilization-records-list.md).
- To track price trends for an NDC rather than individual datastore records, use [data-medicaid/prices-history](prices-history.md).
- Data comes from Medicaid open data: SDUD and NADAC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-medicaid/drug-utilization-records-get.json`](../../../catalog/models/data-medicaid/drug-utilization-records-get.json) · Store page: https://www.sandbase.ai/model/data-medicaid/drug-utilization-records-get
