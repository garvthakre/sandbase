# FHFA House Price Index datasets Source Status API: pricing, parameters and code examples

`fhfa/source-status` · data API · FHFA House Price Index datasets · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fhfa-house-price-index-datasets.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fhfa%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a collection run, to learn whether a dataset moved since the last snapshot, and to get the URL and size of files the downstream fetches itself (annual_zip5).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fhfa%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fhfa%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fhfa/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fhfa/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fhfa/source-status", {});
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
	result, err := c.Run(ctx, "fhfa/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fhfa/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset` | string |  | Check one dataset in depth (content hash, latest period, record count). Omit for the cheap all-datasets header check.  |

## Details

This endpoint returns status metadata, download URLs, file sizes, and release schedules for FHFA House Price Index datasets. Making an empty request performs a fast HTTP header check across all available datasets to retrieve file availability and sizes. Specifying an optional dataset identifier triggers a deeper fetch to compute checksums, record counts, and the latest period covered.

### Use cases

- Checking file sizes and update timestamps before running scheduled data extraction pipelines.
- Retrieving direct file URLs and size boundaries for datasets that require direct downstream downloading.
- Fetching the official FHFA release calendar to align future ingestion jobs with scheduled data drops.
- Verifying file integrity and latest reporting periods for specific tables like the HPI master file.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fhfa/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | No | Check one dataset in depth (content hash, latest period, record count). Omit for the cheap all-datasets header check. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "datasets": [
    {
      "content_type": "text/csv; charset=utf-8",
      "dataset": "master",
      "developmental": false,
      "file_url": "https://www.fhfa.gov/hpi/download/monthly/hpi_master.csv",
      "format": "csv",
      "hand_off": false,
      "last_modified": null,
      "latest_period": null,
      "list_supported": true,
      "publication_id": null,
      "record_count": null,
      "retrieved_at": "2026-12-28T16:05:29Z",
      "segment_key": "row_offset",
      "sha256": null,
      "sha256_scope": null,
      "size_bytes": 17265646,
      "title": "HPI master file: all indexes, all geographies (monthly and quarterly)"
    }
  ],
  "mode": "headers",
  "next_release": {
    "date": "2026-12-29",
    "last_included_data": "October 2026",
    "release_type": "Monthly Index"
  },
  "observed_at_ms": 1798473929858,
  "release_calendar": [
    {
      "date": "2026-12-29",
      "last_included_data": "October 2026",
      "release_type": "Monthly Index"
    }
  ],
  "release_calendar_url": "https://www.fhfa.gov/data/hpi",
  "retrieved_at": "2026-12-28T16:05:29Z",
  "source_url": "https://www.fhfa.gov/data/hpi/datasets"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `datasets[].dataset` | Unique internal identifier string for the dataset, such as master, annual_state, or annual_cbsa. |
| `datasets[].file_url` | Direct source download URL for the dataset file. |
| `datasets[].size_bytes` | Total file size measured in bytes. |
| `datasets[].hand_off` | Boolean flag indicating whether the file cannot be parsed inline and must be downloaded directly by the client. |
| `datasets[].title` | Human-readable description and scope of the dataset. |
| `mode` | Inspection mode executed for the response, such as headers for light checks. |
| `next_release.date` | ISO 8601 calendar date (YYYY-MM-DD) of the next scheduled FHFA data release. |
| `release_calendar[].release_type` | Category of publication scheduled on the calendar, such as Monthly Index or Quarterly Index. |

### Notes

- When the optional dataset parameter is omitted, the endpoint defaults to headers mode and leaves sha256, latest_period, record_count, and publication_id as null.
- Large files exceeding internal processing caps (such as annual_zip5) always have hand_off set to true and return only URL and size attributes.
- Downstream applications that need to query parsed row records should use [fhfa/records-list](records-list.md) or [fhfa/records-get](records-get.md).
- Data comes from FHFA House Price Index datasets and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fhfa/source-status.json`](../../../catalog/models/fhfa/source-status.json) · Store page: https://www.sandbase.ai/model/fhfa/source-status
