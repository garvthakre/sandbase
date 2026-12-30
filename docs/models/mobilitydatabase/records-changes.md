# MobilityData Mobility Database Records Changes API: pricing, parameters and code examples

`mobilitydatabase/records-changes` · data API · MobilityData Mobility Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mobilitydata-mobility-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mobilitydatabase%2Frecords-changes#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

List the dataset versions MobilityData mirrored since a given date to decide which publications to collect.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mobilitydatabase%2Frecords-changes#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mobilitydatabase%2Frecords-changes#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mobilitydatabase/records-changes", "feed_id": "mdb-292"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mobilitydatabase/records-changes', {'feed_id': 'mdb-292'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mobilitydatabase/records-changes", {
  "feed_id": "mdb-292"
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
	result, err := c.Run(ctx, "mobilitydatabase/records-changes", sandbase.Params{
		"feed_id": "mdb-292",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mobilitydatabase/records-changes` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Page size; default 20.  |
| `offset` | number |  | Items to skip; default 0.  |
| `feed_id` | string | yes | Feed id.  |
| `downloaded_after` | string |  | ISO 8601 date or date-time; only datasets downloaded after it. Pattern: ^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}:\d{2}(\.\d+)?(Z\|[+-]\d{2}:\d{2})?)?$.  |
| `downloaded_before` | string |  | ISO 8601 date or date-time; only datasets downloaded before it. Pattern: ^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}:\d{2}(\.\d+)?(Z\|[+-]\d{2}:\d{2})?)?$.  |

## Details

This API returns the version history of mirrored GTFS datasets for a specific transit feed, ordered newest first. It provides dataset metadata including download timestamps, file hashes, hosted download URLs, service date ranges, and validation reports. Requests require a target `feed_id` and can optionally be filtered by download date boundaries.

### Use cases

- Identify new feed versions published since your pipeline's last sync timestamp.
- Verify the integrity of downloaded GTFS archives using MD5 and SHA-256 hashes.
- Retrieve historical GTFS files to inspect schedule changes across past service date ranges.
- Check validation report summaries to evaluate feed quality and warning counts before ingestion.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mobilitydatabase/records-changes" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"feed_id": "mdb-292"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `downloaded_after` | string | No | ISO 8601 date or date-time; only datasets downloaded after it. Pattern: ^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}:\d{2}(\.\d+)?(Z/[+-]\d{2}:\d{2})?)?$. |
| `downloaded_before` | string | No | ISO 8601 date or date-time; only datasets downloaded before it. Pattern: ^\d{4}-\d{2}-\d{2}(T\d{2}:\d{2}:\d{2}(\.\d+)?(Z/[+-]\d{2}:\d{2})?)?$. |
| `feed_id` | string | Yes | Feed id. |
| `limit` | number | No | Page size; default 20. |
| `offset` | number | No | Items to skip; default 0. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "dataset_count": 20,
  "datasets": [
    {
      "agency_timezone": "America/Denver",
      "bounding_box": {
        "maximum_latitude": 46.924218,
        "maximum_longitude": -113.865247,
        "minimum_latitude": 46.819761,
        "minimum_longitude": -114.08799
      },
      "downloaded_at": "2026-07-09T00:48:39.851260Z",
      "feed_id": "mdb-292",
      "hash": "0fee0b84cb8ef94d3320ae679f592648625efd3d2a412b53bceb48ab696d6a93",
      "hash_md5": "1603c929f1b79420cffe3df634dcdaa3",
      "hosted_url": "https://files.mobilitydatabase.org/mdb-292/mdb-292-202607090048/mdb-292-202607090048.zip",
      "id": "mdb-292-202607090048",
      "note": null,
      "publication_id": "mdb-292-202607090048",
      "retrieved_at": "2026-12-28T15:54:16Z",
      "service_date_range_end": "2027-02-16T06:59:00Z",
      "service_date_range_start": "2026-07-03T06:00:00Z",
      "source_record_id": "mdb-292:mdb-292-202607090048",
      "source_url": "https://api.mobilitydatabase.org/v1/datasets/gtfs/mdb-292-202607090048",
      "unzipped_folder_size_mb": 2.64,
      "validation_report": {
        "features": [
          "Route Colors"
        ],
        "report_html_url": "https://files.mobilitydatabase.org/mdb-292/mdb-292-202607090048/report_9.0.1.html",
        "report_json_url": "https://files.mobilitydatabase.org/mdb-292/mdb-292-202607090048/report_9.0.1.json",
        "total_error": 0,
        "total_info": 0,
        "total_warning": 1,
        "validated_at": "2026-12-02T16:31:58Z",
        "validator_version": "9.0.1"
      },
      "zipped_folder_size_mb": 0.45
    }
  ],
  "feed_id": "mdb-292",
  "next_offset": 20,
  "observed_at_ms": 1798473256942,
  "retrieved_at": "2026-12-28T15:54:16Z",
  "source_url": "https://api.mobilitydatabase.org/v1/gtfs_feeds/mdb-292/datasets?limit=20&offset=0"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `dataset_count` | Total number of dataset versions returned in the current response page. |
| `datasets[].id` | Unique identifier for the specific mirrored dataset version. |
| `datasets[].downloaded_at` | ISO 8601 UTC timestamp recording when MobilityData mirrored the dataset. |
| `datasets[].hash` | SHA-256 cryptographic hash of the mirrored dataset archive file. |
| `datasets[].hosted_url` | Direct URL to download the mirrored GTFS ZIP archive file. |
| `datasets[].service_date_range_start` | ISO 8601 UTC timestamp indicating the beginning of transit service coverage in the dataset. |
| `datasets[].service_date_range_end` | ISO 8601 UTC timestamp indicating the end of transit service coverage in the dataset. |
| `datasets[].zipped_folder_size_mb` | File size of the compressed GTFS ZIP archive in megabytes. |
| `datasets[].validation_report.total_warning` | Total count of non-fatal validation warnings flagged for this dataset version. |
| `next_offset` | Offset integer to supply in subsequent requests to fetch the next page of results. |

### Notes

- `downloaded_after` and `downloaded_before` filters accept ISO 8601 formatted date or date-time strings.
- Pagination is handled via `limit` (default 20) and `offset` (default 0) query parameters.
- Row-level diffs between versions are not provided by this endpoint and must be computed downstream.
- To look up feed identifiers before inspecting version history, query [mobilitydatabase/feeds-search](feeds-search.md).
- Data comes from MobilityData Mobility Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mobilitydatabase/records-changes.json`](../../../catalog/models/mobilitydatabase/records-changes.json) · Store page: https://www.sandbase.ai/model/mobilitydatabase/records-changes
