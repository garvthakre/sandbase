# CMS data.cms.gov Drug Spending Drug Spending Datasets API: pricing, parameters and code examples

`data-cms/drug-spending-drug-spending-datasets` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fdrug-spending-drug-spending-datasets#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Discover which drug spending datasets exist, their ids, current version and coverage before calling source_status, records_list or records_get.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-drug-spending-datasets#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-drug-spending-datasets#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/drug-spending-drug-spending-datasets"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/drug-spending-drug-spending-datasets', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/drug-spending-drug-spending-datasets", {});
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
	result, err := c.Run(ctx, "data-cms/drug-spending-drug-spending-datasets", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/drug-spending-drug-spending-datasets` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset` | string |  | Dataset key: part_d_annual (Medicare Part D Spending by Drug), part_d_quarterly (Medicare Quarterly Part D Spending by Drug), part_b_annual (Medicare Part B Spending by Drug), part_b_quarterly (Medicare Quarterly Part…  |

## Details

This API returns catalogue metadata for Medicare and Medicaid drug spending datasets hosted on data.cms.gov, including stable identifiers, current version IDs, row counts, direct CSV download URLs, and historical version details. It accepts an optional dataset key to scope the response to a single dataset instead of the full catalogue.

### Use cases

- Discover active dataset UUIDs and publication IDs before querying row-level records via [data-cms/drug-spending-records-list](drug-spending-records-list.md).
- Retrieve direct download URLs and SHA-1 checksums for bulk CSV files across Part B, Part D, or Medicaid spending programs.
- Inspect available reporting years or quarters and schema column lists across specific drug spending programs.
- Locate official data dictionaries and methodology documentation attached to each spending dataset.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/drug-spending-drug-spending-datasets" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | No | Dataset key: part_d_annual (Medicare Part D Spending by Drug), part_d_quarterly (Medicare Quarterly Part D Spending by Drug), part_b_annual (Medicare Part B Spending by Drug), part_b_quarterly (Medicare Quarterly Part B Spending by Drug), medicaid_annual (Medicaid Spending by Drug), part_d_geography (Medicare Part D Prescribers - by Geography and Drug). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 6,
  "datasets": [
    {
      "api_url": "https://data.cms.gov/data-api/v1/dataset/7e0b4365-fd63-4a29-8f5e-e0ac9f66a81b/data",
      "attachments": [
        {
          "bytes": 298226,
          "name": "Medicare Part D Spending by Drug Data Dictionary 2024",
          "url": "https://data.cms.gov/sites/default/files/2026-06/Medicare%20Part%20D%20Spending%20by%20Drug%20Data%20Dictionary%2020260603_508.pdf"
        }
      ],
      "cadence": "annual",
      "column_count": 46,
      "columns": [
        "Brnd_Name"
      ],
      "csv_bytes": 5326806,
      "csv_modified_at": "2026-06-09T15:14:23Z",
      "csv_sha1": "08c444a0025124026f6e5812b9cb13fe3194796a",
      "csv_url": "https://data.cms.gov/sites/default/files/2026-06/98218f98-166c-4723-8438-c344a4ef96a6/DSD_PTD_RY26_P04_V10_DY24_BGM.csv",
      "dataset": "part_d_annual",
      "dataset_uuid": "7e0b4365-fd63-4a29-8f5e-e0ac9f66a81b",
      "import_status": "OK",
      "key_columns": [
        "Brnd_Name"
      ],
      "modified": "2026-06-25",
      "name": "Medicare Part D Spending by Drug",
      "page_url": "https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug/medicare-part-d-spending-by-drug",
      "periods": [
        "2020"
      ],
      "publication_id": "da5ff50b-e5da-42de-b68b-6cfac1f64f35",
      "record_count": 14536,
      "version": "2024-01-01",
      "versions": [
        {
          "columns": 46,
          "last_updated": "2026-06-25",
          "rows": 14536,
          "version": "2024-01-01",
          "version_uuid": "da5ff50b-e5da-42de-b68b-6cfac1f64f35"
        }
      ]
    }
  ],
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), Medicare Part D Spending by Drug, Medicare Quarterly Part D Spending by Drug, Medicare Part B Spendin...",
    "name": "Public domain (U.S. Government work)",
    "url": "https://data.cms.gov/about"
  },
  "observed_at_ms": 1798476236733,
  "retrieved_at": "2026-12-28T16:43:48Z",
  "source_url": "https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of drug spending datasets returned in the datasets array. |
| `datasets[].dataset` | Internal short identifier for the dataset, such as part_d_annual or part_b_quarterly. |
| `datasets[].dataset_uuid` | Stable UUID assigned to the dataset on data.cms.gov. |
| `datasets[].publication_id` | UUID identifying the specific published release or revision currently active. |
| `datasets[].record_count` | Total number of data rows in the current version of the dataset. |
| `datasets[].csv_url` | Direct HTTPS URL to download the full dataset as a CSV file. |
| `datasets[].csv_sha1` | SHA-1 cryptographic hash of the downloadable CSV file. |
| `datasets[].periods[]` | List of reporting years or quarters covered by the dataset, formatted as individual years (e.g., '2022') or quarters (e.g., '2026 (Q1-Q2)'). |
| `datasets[].attachments[].url` | Direct URL to supplementary documentation, such as PDF methodology guides or Excel reference files. |
| `datasets[].versions[].version_uuid` | UUID of an individual historical or current version of the dataset. |

### Notes

- To catalogue a single dataset and reduce response size, supply the dataset parameter with a valid key (e.g., part_d_annual, part_d_quarterly, part_b_annual, part_b_quarterly, medicaid_annual, or part_d_geography).
- Sending an empty request body returns metadata for all six supported Medicare and Medicaid datasets.
- Use the returned dataset_uuid and publication_id values to query granular metrics via [data-cms/drug-spending-records-get](drug-spending-records-get.md) or check publication freshness via [data-cms/drug-spending-source-status](drug-spending-source-status.md).
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/drug-spending-drug-spending-datasets.json`](../../../catalog/models/data-cms/drug-spending-drug-spending-datasets.json) · Store page: https://www.sandbase.ai/model/data-cms/drug-spending-drug-spending-datasets
