# MobilityData Mobility Database Source Status API: pricing, parameters and code examples

`mobilitydatabase/source-status` · data API · MobilityData Mobility Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mobilitydata-mobility-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mobilitydatabase%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Decide whether a feed has a new dataset since the last collection, and whether records_list can read it or must hand the producer URL off.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mobilitydatabase%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mobilitydatabase%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mobilitydatabase/source-status", "feed_id": "mdb-292"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mobilitydatabase/source-status', {'feed_id': 'mdb-292'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mobilitydatabase/source-status", {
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
	result, err := c.Run(ctx, "mobilitydatabase/source-status", sandbase.Params{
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

Same call via the path form: `POST /v1/api/mobilitydatabase/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `feed_id` | string | yes | Catalog feed id such as mdb-292 or tld-5893, or a pasted mobilitydatabase.org/feeds/gtfs/{id} URL.  |

## Details

This API returns version, metadata, and validation details for a single GTFS feed's latest published dataset. It requires a feed identifier or a Mobility Database feed URL to check update status, file hashes, and downstream processing compatibility.

### Use cases

- Check whether a feed has published a new dataset release since your last collection run.
- Determine whether a feed archive can be directly ingested with [mobilitydatabase/records-list](records-list.md) or requires external downloading due to file size or authentication limits.
- Verify data integrity by comparing local zip files against posted SHA-256 and MD5 hashes.
- Inspect feed validation metrics, geographic bounding boxes, and active service date ranges before scheduling data imports.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mobilitydatabase/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"feed_id": "mdb-292"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed_id` | string | Yes | Catalog feed id such as mdb-292 or tld-5893, or a pasted mobilitydatabase.org/feeds/gtfs/{id} URL. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "agency_timezone": "America/Denver",
  "authentication_type": 0,
  "bounding_box": {
    "maximum_latitude": 46.924218,
    "maximum_longitude": -113.865247,
    "minimum_latitude": 46.819761,
    "minimum_longitude": -114.08799
  },
  "content_hash": "0fee0b84cb8ef94d3320ae679f592648625efd3d2a412b53bceb48ab696d6a93",
  "feed_id": "mdb-292",
  "feed_name": "",
  "file_url": "https://www.mountainline.com/files/MUTD_GTFS.zip",
  "handoff_reason": null,
  "has_dataset": true,
  "hash_md5": "1603c929f1b79420cffe3df634dcdaa3",
  "hosted_url": "https://files.mobilitydatabase.org/mdb-292/mdb-292-202607090048/mdb-292-202607090048.zip",
  "is_official": true,
  "license_url": "",
  "observed_at_ms": 1798473259021,
  "provider": "Mountain Line",
  "publication_id": "mdb-292-202607090048",
  "published_at": "2026-07-09T00:48:39.851260Z",
  "readable": true,
  "record_count": null,
  "retrieved_at": "2026-12-28T15:54:18Z",
  "service_date_range_end": "2027-02-16T06:59:00Z",
  "service_date_range_start": "2026-07-03T06:00:00Z",
  "source_record_id": "mdb-292",
  "source_url": "https://mobilitydatabase.org/feeds/gtfs/mdb-292",
  "status": "active",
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
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_id` | The unique catalog identifier for the GTFS feed, such as mdb-292. |
| `publication_id` | Identifier for the specific versioned dataset release, typically combining the feed ID and timestamp. |
| `content_hash` | The SHA-256 hash of the mirrored dataset zip archive. |
| `hash_md5` | The MD5 checksum string for the mirrored dataset zip archive. |
| `readable` | Boolean indicating whether dataset rows can be directly read and parsed by catalog processing endpoints. |
| `handoff_reason` | Explanation string if the file cannot be directly processed, such as exceeding 32 MiB or requiring an API key, otherwise null. |
| `service_date_range_start` | The ISO 8601 UTC timestamp marking the beginning of transit service defined in the feed. |
| `service_date_range_end` | The ISO 8601 UTC timestamp marking the end of transit service defined in the feed. |
| `validation_report.total_error` | The total count of fatal errors reported during automated validation of the GTFS dataset. |
| `zipped_folder_size_mb` | The size of the compressed dataset archive measured in megabytes. |

### Notes

- Accepts either an internal catalog identifier (such as `mdb-292` or `tld-5893`) or a complete `mobilitydatabase.org/feeds/gtfs/{id}` URL as the `feed_id` parameter.
- When `readable` is false, `handoff_reason` details why automated processing cannot continue, such as archives over 32 MiB or feeds requiring private credentials.
- Use [mobilitydatabase/records-list](records-list.md) to fetch table rows from readable datasets, or [mobilitydatabase/feeds-search](feeds-search.md) to locate feed identifiers by agency or location.
- Data comes from MobilityData Mobility Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mobilitydatabase/source-status.json`](../../../catalog/models/mobilitydatabase/source-status.json) · Store page: https://www.sandbase.ai/model/mobilitydatabase/source-status
