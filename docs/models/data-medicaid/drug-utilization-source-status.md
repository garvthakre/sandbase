# Medicaid open data: SDUD and NADAC Drug Utilization Source Status API: pricing, parameters and code examples

`data-medicaid/drug-utilization-source-status` · data API · Medicaid open data: SDUD and NADAC · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/medicaid-open-data-sdud-and-nadac.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-medicaid%2Fdrug-utilization-source-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before or between collections, to see whether SDUD {year} or NADAC {year} moved since the last snapshot, and to hand off the bulk file URL, size and hash.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-medicaid%2Fdrug-utilization-source-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-medicaid%2Fdrug-utilization-source-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-medicaid/drug-utilization-source-status", "dataset": "sdud", "year": 1991}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-medicaid/drug-utilization-source-status', {'dataset': 'sdud', 'year': 1991})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-medicaid/drug-utilization-source-status", {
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
	result, err := c.Run(ctx, "data-medicaid/drug-utilization-source-status", sandbase.Params{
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

Same call via the path form: `POST /v1/api/data-medicaid/drug-utilization-source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number | yes | Calendar year of the dataset; resolved to its dataset id through the catalogue title.  |
| `state` | string |  | SDUD only: two-letter state code as published (AK..WY, DC, PR, and XX for the national total). Pattern: ^[A-Z]{2}$.  |
| `dataset` | string | yes | sdud = State Drug Utilization Data (one dataset per year, 1991 onwards); nadac = NADAC (National Average Drug Acquisition Cost), one dataset per year, 2013 onwards.  |
| `quarter` | number |  | SDUD only: calendar quarter.  |
| `as_of_date` | string |  | NADAC only: weekly as_of_date (YYYY-MM-DD, Wednesdays). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$.  |

## Details

This API returns metadata and source status for a single dataset year of State Drug Utilization Data (SDUD) or National Average Drug Acquisition Cost (NADAC). It provides publication timestamps, record counts, file sizes, and download URLs along with HTTP ETags. Requests require the target dataset and year, with optional filters for quarters, states, or specific weekly report dates.

### Use cases

- Detecting whether an annual SDUD or NADAC dataset has updated since your last sync without downloading the entire file.
- Retrieving the direct bulk CSV download URL and verifying its byte size before running an ingest pipeline.
- Validating expected record counts for a dataset or segment prior to pulling individual rows through [data-medicaid/drug-utilization-records-list](drug-utilization-records-list.md).
- Capturing publication hashes and revision timestamps to ensure data provenance and reproducibility in audits.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-medicaid/drug-utilization-source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataset": "sdud", "year": 1991}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `as_of_date` | string | No | NADAC only: weekly as_of_date (YYYY-MM-DD, Wednesdays). Pattern: ^[0-9]{4}-[0-9]{2}-[0-9]{2}$. |
| `dataset` | string | Yes | sdud = State Drug Utilization Data (one dataset per year, 1991 onwards); nadac = NADAC (National Average Drug Acquisition Cost), one dataset per year, 2013 onwards. |
| `quarter` | number | No | SDUD only: calendar quarter. |
| `state` | string | No | SDUD only: two-letter state code as published (AK..WY, DC, PR, and XX for the national total). Pattern: ^[A-Z]{2}$. |
| `year` | number | Yes | Calendar year of the dataset; resolved to its dataset id through the catalogue title. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": "a92c0b443af4412426fdf2f3d6e83ec1",
  "dataset": "sdud",
  "dataset_id": "ae4d5347-5137-5f6c-b66c-3420fa0316d8",
  "distribution_id": "13d1f0b9-d8c1-5a73-92f7-fd249d8e4b2b",
  "download_url": "https://download.medicaid.gov/data/StateDrugUtilizationData-1991.csv",
  "download_url_ref": "2d58b4d09d546a7e89e271223be3f29a__1775222626__source",
  "etag": "a92c0b443af4412426fdf2f3d6e83ec1:1775147093.855316",
  "hash_source": "download_host_etag_md5",
  "import_version": "1775222626",
  "last_modified": "2026-04-02T16:24:53Z",
  "license": {
    "attribution": "Source: Centers for Medicare & Medicaid Services (CMS), State Drug Utilization Data (SDUD), data.medicaid.gov. Use does not imply CMS endorsement.",
    "name": "Public domain (U.S. Government work)",
    "url": "https://www.usa.gov/publicdomain/label/1.0/"
  },
  "modified": "2026-04-03T13:53:37+00:00",
  "observed_at_ms": 1798476271531,
  "page_limit": 8000,
  "publication_id": "ae4d5347-5137-5f6c-b66c-3420fa0316d8:1775222626",
  "published_at": "2026-04-03T13:53:37+00:00",
  "record_count": 2476814,
  "retrieved_at": "2026-12-28T16:44:31Z",
  "segment": null,
  "segment_count": null,
  "size_bytes": 237940462,
  "source_url": "https://data.medicaid.gov/api/1/metastore/schemas/dataset/items/ae4d5347-5137-5f6c-b66c-3420fa0316d8?show-reference-ids",
  "title": "State Drug Utilization Data 1991",
  "year": 1991
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset` | The code of the queried dataset, such as 'sdud' or 'nadac'. |
| `year` | The calendar year associated with the dataset. |
| `dataset_id` | The unique UUID representing the dataset catalog item. |
| `download_url` | The direct HTTPS URL to download the full CSV file for this dataset year. |
| `etag` | The HTTP ETag header value reported by the download host for cache validation. |
| `last_modified` | The ISO 8601 timestamp indicating when the remote bulk file was last modified. |
| `record_count` | Total number of records contained in the full datastore for this dataset year. |
| `size_bytes` | The total size of the bulk download file in bytes. |
| `content_hash` | The MD5 digest or hash derived from the file headers to verify content integrity. |
| `license.attribution` | The required legal attribution string for using and republishing CMS dataset contents. |

### Notes

- The `dataset` parameter must be 'sdud' (available from 1991 onward) or 'nadac' (available from 2013 onward).
- Filtering by `state` (two-letter code) and `quarter` applies only to SDUD, while `as_of_date` (YYYY-MM-DD on Wednesdays) applies only to NADAC.
- When `state`, `quarter`, or `as_of_date` segments are provided, the response populates `segment_count` instead of leaving it null.
- To read the individual rows rather than the bulk status, use [data-medicaid/drug-utilization-records-list](drug-utilization-records-list.md) or [data-medicaid/prices-search](prices-search.md).
- Data comes from Medicaid open data: SDUD and NADAC and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-medicaid/drug-utilization-source-status.json`](../../../catalog/models/data-medicaid/drug-utilization-source-status.json) · Store page: https://www.sandbase.ai/model/data-medicaid/drug-utilization-source-status
