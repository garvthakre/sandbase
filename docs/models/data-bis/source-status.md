# BIS Data Portal bulk statistics Source Status API: pricing, parameters and code examples

`data-bis/source-status` · data API · BIS Data Portal bulk statistics · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/bis-data-portal-bulk-statistics.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=data-bis%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a records_list crawl, or to answer 'has WS_CPP changed since my last pull?': compare content_sha256 with the one you stored.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=data-bis%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=data-bis%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "data-bis/source-status", "dataflow": "WS_SPP"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('data-bis/source-status', {'dataflow': 'WS_SPP'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("data-bis/source-status", {
  "dataflow": "WS_SPP"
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
	result, err := c.Run(ctx, "data-bis/source-status", sandbase.Params{
		"dataflow": "WS_SPP",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/data-bis/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataflow` | string | yes | Dataflow id, e.g. WS_SPP, WS_DPP, WS_CPP (the portal form BIS,WS_SPP,1.0 is accepted). Pattern: ^[A-Za-z0-9_]{2,40}(,[0-9.]+)?$\|^BIS,[A-Za-z0-9_]{2,40},[0-9.]+$.  |

## Details

This API inspects the latest bulk flat CSV export for a specified Bank for International Settlements (BIS) dataflow. It takes a dataflow identifier and returns metadata including file hashes, size metrics, row counts, and the most recent observation period. Use this endpoint to detect remote data updates before initiating a full data download.

### Use cases

- Compare content_sha256 against a locally stored hash to determine if a dataflow has changed since the last sync.
- Check latest_time_period to verify whether new periods of data have been published before scheduling a crawl.
- Inspect record_count and csv_bytes to estimate resource requirements prior to ingestion.
- Verify data schema and structural compatibility using the returned columns and dimensions lists.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/data-bis/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"dataflow": "WS_SPP"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataflow` | string | Yes | Dataflow id, e.g. WS_SPP, WS_DPP, WS_CPP (the portal form BIS,WS_SPP,1.0 is accepted). Pattern: ^[A-Za-z0-9_]{2,40}(,[0-9.]+)?$/^BIS,[A-Za-z0-9_]{2,40},[0-9.]+$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns": [
    "STRUCTURE"
  ],
  "content_sha256": "15d19a26b7f5b6b10ed557aa955e1879e0ab151a12c9598dea246574119147b1",
  "csv_bytes": 6708645,
  "csv_declared_bytes": 6708645,
  "csv_modified": "2026-12-22T03:01:14",
  "csv_name": "WS_SPP_csv_flat.csv",
  "dataflow": "WS_SPP",
  "dimensions": [
    "FREQ"
  ],
  "etag": "W/\"4af6c-1a29e871551\"",
  "file_url": "https://data.bis.org/static/bulk/WS_SPP_csv_flat.zip",
  "last_modified": "Tue, 22 Dec 2026 16:13:02 GMT",
  "latest_time_period": "2026-Q3",
  "observed_at_ms": 1798474776125,
  "posted_date": "2026-12-23",
  "publication_id": "sha256:15d19a26b7f5b6b10ed557aa955e1879e0ab151a12c9598dea246574119147b1",
  "record_count": 36012,
  "retrieved_at": "2026-12-28T16:19:34Z",
  "series_attribute_rows": 0,
  "series_count": 244,
  "source_url": "https://data.bis.org/bulkdownload",
  "too_large": false,
  "topic_id": "RPP",
  "zip_bytes": 307052
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content_sha256` | The SHA-256 hash of the uncompressed internal CSV file, used to identify distinct data releases. |
| `dataflow` | The identifier of the requested BIS dataflow, such as WS_SPP. |
| `csv_bytes` | The uncompressed size of the extracted CSV file in bytes. |
| `zip_bytes` | The total size of the downloaded bulk ZIP archive in bytes. |
| `latest_time_period` | The most recent reporting period present in the dataset, formatted as a period string like 2026-Q3. |
| `record_count` | The total number of data observation rows contained in the CSV. |
| `series_count` | The number of distinct time series tracked within the dataflow. |
| `columns[]` | Column header names present in the uncompressed flat CSV file. |
| `csv_modified` | The ISO 8601 timestamp representing the internal modification date of the CSV file inside the ZIP archive. |

### Notes

- The dataflow parameter accepts standard identifiers like WS_SPP or fully qualified portal formats like BIS,WS_SPP,1.0.
- The etag and last_modified response values are informational and can vary across different backend source nodes.
- Call this endpoint to verify updates before executing record queries via [data-bis/records-list](records-list.md) or [data-bis/records-get](records-get.md).
- Data comes from BIS Data Portal bulk statistics and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/data-bis/source-status.json`](../../../catalog/models/data-bis/source-status.json) · Store page: https://www.sandbase.ai/model/data-bis/source-status
