# CMS data.cms.gov Drug Spending Source Status API: pricing, parameters and code examples

`data-cms/drug-spending-source-status` · data API · CMS data.cms.gov · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/cms-data-cms-gov.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-cms%2Fdrug-spending-source-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Decide whether a dataset has a new release since the last collection, or hand off the CSV URL, size and hash.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-source-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-cms%2Fdrug-spending-source-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-cms/drug-spending-source-status", "dataset": "part_d_annual"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-cms/drug-spending-source-status', {'dataset': 'part_d_annual'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-cms/drug-spending-source-status", {
  "dataset": "part_d_annual"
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
	result, err := c.Run(ctx, "data-cms/drug-spending-source-status", sandbase.Params{
		"dataset": "part_d_annual",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-cms/drug-spending-source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset` | string | yes | Dataset key: part_d_annual (Medicare Part D Spending by Drug), part_d_quarterly (Medicare Quarterly Part D Spending by Drug), part_b_annual (Medicare Part B Spending by Drug), part_b_quarterly (Medicare Quarterly Part…  |

## Details

This endpoint returns metadata and publication status for a specified CMS drug spending dataset without reading individual rows. It provides the latest publication identifier, version label, direct CSV download URL, file size, SHA-1 checksum, and schema dimensions. Requests require a single dataset key identifying the program.

### Use cases

- Check whether a newer version of a drug spending dataset has been published since your last ingestion run.
- Obtain the direct CSV URL, byte size, and SHA-1 hash to download and validate the complete data dump.
- Inspect total record and column counts before provisioning storage or triggering pipeline transformations.
- Verify the import status and publication UUID before reading rows through record-level endpoints.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-cms/drug-spending-source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "part_d_annual"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | Yes | Dataset key: part_d_annual (Medicare Part D Spending by Drug), part_d_quarterly (Medicare Quarterly Part D Spending by Drug), part_b_annual (Medicare Part B Spending by Drug), part_b_quarterly (Medicare Quarterly Part B Spending by Drug), medicaid_annual (Medicaid Spending by Drug), part_d_geography (Medicare Part D Prescribers - by Geography and Drug). |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "column_count": 46,
  "content_hash": "08c444a0025124026f6e5812b9cb13fe3194796a",
  "dataset": "part_d_annual",
  "dataset_uuid": "7e0b4365-fd63-4a29-8f5e-e0ac9f66a81b",
  "file_bytes": 5326806,
  "file_modified_at": "2026-06-09T15:14:23Z",
  "file_name": "DSD_PTD_RY26_P04_V10_DY24_BGM.csv",
  "file_url": "https://data.cms.gov/sites/default/files/2026-06/98218f98-166c-4723-8438-c344a4ef96a6/DSD_PTD_RY26_P04_V10_DY24_BGM.csv",
  "hash_source": "publisher_csv_sha1",
  "import_status": "OK",
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), Medicare Part D Spending by Drug. Use does not imply CMS endorsement.",
    "name": "Public domain (U.S. Government work)",
    "url": "https://data.cms.gov/about"
  },
  "name": "Medicare Part D Spending by Drug",
  "observed_at_ms": 1798476240088,
  "page_url": "https://data.cms.gov/summary-statistics-on-use-and-payments/medicare-medicaid-spending-by-drug/medicare-part-d-spending-by-drug",
  "publication_id": "da5ff50b-e5da-42de-b68b-6cfac1f64f35",
  "published_at": "2026-06-25",
  "record_count": 14536,
  "retrieved_at": "2026-12-28T16:43:59Z",
  "source_url": "https://data.cms.gov/data-api/v1/slug?path=%2Fsummary-statistics-on-use-and-payments%2Fmedicare-medicaid-spending-by-drug%2Fmedicare-part-d-spending-by-drug",
  "version": "2024-01-01"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset` | The program dataset key supplied in the request (such as part_d_annual). |
| `publication_id` | UUID representing the specific release or publication version of the dataset. |
| `version` | Label or effective date string assigned to the dataset version (e.g., 2024-01-01). |
| `file_url` | Direct HTTPS URL to download the full published CSV file. |
| `file_bytes` | Total size of the primary CSV file in bytes. |
| `content_hash` | SHA-1 hash string provided by the publisher for file integrity verification. |
| `record_count` | Total number of data rows in the published dataset. |
| `column_count` | Total number of data fields or columns defined in the dataset schema. |
| `import_status` | Availability and processing status of the dataset version, such as OK. |

### Notes

- The dataset parameter only accepts valid keys: part_d_annual, part_d_quarterly, part_b_annual, part_b_quarterly, medicaid_annual, or part_d_geography.
- This endpoint does not return data rows; use [data-cms/drug-spending-records-list](drug-spending-records-list.md) to query the underlying records.
- Dates and timestamps are returned in ISO 8601 UTC format (for example, file_modified_at) or Unix epoch milliseconds (observed_at_ms).
- Data comes from CMS data.cms.gov and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-cms/drug-spending-source-status.json`](../../../catalog/models/data-cms/drug-spending-source-status.json) · Store page: https://www.sandbase.ai/model/data-cms/drug-spending-source-status
