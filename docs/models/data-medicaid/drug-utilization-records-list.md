# Medicaid open data: SDUD and NADAC Drug Utilization Records List API: pricing, parameters and code examples

`data-medicaid/drug-utilization-records-list` · data API · Medicaid open data: SDUD and NADAC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/medicaid-open-data-sdud-and-nadac.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-medicaid%2Fdrug-utilization-records-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collect the full current SDUD {year} or NADAC {year} table, or one state/quarter or one weekly as_of_date of it, page by page via meta.page.next_cursor.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-medicaid%2Fdrug-utilization-records-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-medicaid%2Fdrug-utilization-records-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-medicaid/drug-utilization-records-list", "dataset": "sdud", "year": 1991}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-medicaid/drug-utilization-records-list', {'dataset': 'sdud', 'year': 1991})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-medicaid/drug-utilization-records-list", {
  "dataset": "sdud",
  "year": 1991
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
	result, err := c.Run(ctx, "data-medicaid/drug-utilization-records-list", sandbase.Params{
		"dataset": "sdud",
		"year": 1991,
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-medicaid/drug-utilization-records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | Calendar year of the dataset; resolved to its dataset id through the catalogue title.  |
| `state` | string |  | SDUD only: two-letter state code as published (AK..WY, DC, PR, and XX for the national total). Pattern: ^[A-Z]{2}$.  |
| `dataset` | string | yes | sdud = State Drug Utilization Data (one dataset per year, 1991 onwards); nadac = NADAC (National Average Drug Acquisition Cost), one dataset per year, 2013 onwards.  |
| `quarter` | number |  | SDUD only: calendar quarter.  |
| `page_size` | number |  | Rows per page (default 8000, the datastore maximum).  |
| `as_of_date` | string |  | NADAC only: weekly as_of_date (YYYY-MM-DD, Wednesdays). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |
| `continuation` | string |  | Opaque cursor from the previous page's meta.page.next_cursor. `dataset` and `year` must match the cursor; segment filters are taken from the cursor.  |

## Details

This API returns paginated records from Medicaid State Drug Utilization Data (SDUD) or National Average Drug Acquisition Cost (NADAC) tables for a given calendar year. Requests require specifying the target `dataset` ('sdud' or 'nadac') and the `year`. You can optionally filter by state, quarter, or weekly NADAC acquisition date (`as_of_date`).

### Use cases

- Exporting an entire year of Medicaid state drug utilization rows across all states and quarters.
- Retrieving all drug utilization records for a specific state and calendar quarter.
- Downloading complete weekly NADAC acquisition cost survey records for a selected date.
- Incrementally ingesting annual Medicaid drug statistics into an analytics warehouse using continuation cursors.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-medicaid/drug-utilization-records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "sdud", "year": 1991}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `as_of_date` | string | No | NADAC only: weekly as_of_date (YYYY-MM-DD, Wednesdays). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `continuation` | string | No | Opaque cursor from the previous page's meta.page.next_cursor. `dataset` and `year` must match the cursor; segment filters are taken from the cursor. |
| `dataset` | string | Yes | sdud = State Drug Utilization Data (one dataset per year, 1991 onwards); nadac = NADAC (National Average Drug Acquisition Cost), one dataset per year, 2013 onwards. |
| `page_size` | number | No | Rows per page (default 8000, the datastore maximum). |
| `quarter` | number | No | SDUD only: calendar quarter. |
| `state` | string | No | SDUD only: two-letter state code as published (AK..WY, DC, PR, and XX for the national total). Pattern: ^[A-Z]{2}$. |
| `year` | number | Yes | Calendar year of the dataset; resolved to its dataset id through the catalogue title. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 4252,
  "dataset": "sdud",
  "dataset_id": "ae4d5347-5137-5f6c-b66c-3420fa0316d8",
  "distribution_id": "13d1f0b9-d8c1-5a73-92f7-fd249d8e4b2b",
  "has_more": true,
  "import_version": "1775222626",
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), State Drug Utilization Data (SDUD), data.medicaid.gov. Use does not imply CMS endorsement.",
    "name": "Public domain (U.S. Government work)",
    "url": "https://www.usa.gov/publicdomain/label/1.0/"
  },
  "modified": "2026-04-03T13:53:37+00:00",
  "observed_at_ms": 1798476275625,
  "offset": 0,
  "publication_id": "ae4d5347-5137-5f6c-b66c-3420fa0316d8:1775222626",
  "records": [
    {
      "labeler_code": "00002",
      "medicaid_amount_reimbursed": null,
      "ndc": "00002026002",
      "non_medicaid_amount_reimbursed": null,
      "number_of_prescriptions": null,
      "package_size": "02",
      "product_code": "0260",
      "product_name": "DELTALIN 1",
      "publication_id": "ae4d5347-5137-5f6c-b66c-3420fa0316d8:1775222626",
      "quarter": 1,
      "retrieved_at": "2026-12-28T16:44:35Z",
      "source_record_id": "FFSU|AK|00002026002|1991|1",
      "source_url": "https://data.medicaid.gov/api/1/datastore/query/ae4d5347-5137-5f6c-b66c-3420fa0316d8/0?conditions%5B0%5D%5Bproperty%5D=utilization_type&conditions%5B0%5D%5Bv...",
      "state": "AK",
      "suppression_used": true,
      "total_amount_reimbursed": null,
      "units_reimbursed": null,
      "utilization_type": "FFSU",
      "year": 1991
    }
  ],
  "retrieved_at": "2026-12-28T16:44:35Z",
  "segment": {
    "as_of_date": null,
    "key": "AK|1",
    "quarter": 1,
    "state": "AK"
  },
  "segment_total": 4252,
  "segments_remaining": 192,
  "source_url": "https://data.medicaid.gov/api/1/datastore/query/ae4d5347-5137-5f6c-b66c-3420fa0316d8/0?conditions%5B0%5D%5Bproperty%5D=state&conditions%5B0%5D%5Bvalue%5D=AK&...",
  "title": "State Drug Utilization Data 1991",
  "year": 1991
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | The number of records returned in the current page. |
| `has_more` | Boolean flag indicating whether further pages or segments exist for the requested dataset. |
| `records[].ndc` | The 11-digit National Drug Code identifying the labeler, product, and package size. |
| `records[].product_name` | The commercial or chemical trade name of the drug product. |
| `records[].utilization_type` | Program category code for the claim, such as Fee-for-Service ('FFSU') or Managed Care ('MCOU'). |
| `records[].suppression_used` | Boolean indicating whether utilization or reimbursement values were suppressed to protect patient privacy. |
| `records[].source_record_id` | Unique pipe-delimited record identifier combining utilization type, state, NDC, year, and quarter. |
| `segment.key` | Identifier for the current data segment being traversed, such as state and quarter ('AK/1'). |
| `segments_remaining` | The number of state-quarter or weekly date segments remaining in the dataset year. |

### Notes

- Pagination is cursor-based; pages contain up to 8,000 rows and will never cross over between different states, quarters, or weekly survey dates.
- The cursor validates the exact import version of the dataset, and continuing a query after the dataset version has updated will return an invalid input error with code publication_changed.
- To look up prices for a specific NDC or drug name across time instead of running a bulk table export, use [data-medicaid/prices-search](prices-search.md) or [data-medicaid/prices-history](prices-history.md).
- Data comes from Medicaid open data: SDUD and NADAC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-medicaid/drug-utilization-records-list.json`](../../../catalog/models/data-medicaid/drug-utilization-records-list.json) · Store page: https://www.sandbase.ai/model/data-medicaid/drug-utilization-records-list
