# US EPA ECHO Water Systems Source Status API: pricing, parameters and code examples

`echo-epa/water-systems-source-status` · data API · US EPA ECHO · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/us-epa-echo.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=echo-epa%2Fwater-systems-source-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a listing run, to see whether the publication changed; or to get the URL and size of a national file this program does not read.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Fwater-systems-source-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=echo-epa%2Fwater-systems-source-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "echo-epa/water-systems-source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('echo-epa/water-systems-source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("echo-epa/water-systems-source-status", {});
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
	result, err := c.Run(ctx, "echo-epa/water-systems-source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/echo-epa/water-systems-source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset` | string |  | `sdwa` (SDWA_latest_downloads.zip), `system_search` (SDWA_system_search_download.zip), `sdwa_all_fields`, `echo_exporter`, `npdes`, `rcra`, `icis_air`, `frs`, `case_downloads`, or any `.zip` file name listed at…  |

## Details

This API returns publication metadata, file sizes, HTTP ETags, and internal archive contents for EPA ECHO bulk download files. It requires a `dataset` identifier or specific zip file name. For Safe Drinking Water Act (SDWA) archives, it also returns individual zip member offsets, CRC-32 checksums, and the upstream SDWIS extraction schedule.

### Use cases

- Checking whether an ECHO data file has changed before initiating an ingestion or sync pipeline.
- Obtaining byte offsets and file sizes of internal CSV members to perform targeted HTTP range requests.
- Determining the scheduled date for the next upstream EPA SDWIS database extraction.
- Retrieving the direct download URL, ETag, and byte size for unparsed ECHO files like NPDES or RCRA zips.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/echo-epa/water-systems-source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | No | `sdwa` (SDWA_latest_downloads.zip), `system_search` (SDWA_system_search_download.zip), `sdwa_all_fields`, `echo_exporter`, `npdes`, `rcra`, `icis_air`, `frs`, `case_downloads`, or any `.zip` file name listed at https://echo.epa.gov/files/echodownloads/. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": null,
  "content_hash_note": "echo.epa.gov posts no checksums; the version pin is the Apache ETag (inode-size-mtime) plus Content-Length. Per-member CRC-32 values from the zip directory a...",
  "dataset": "sdwa",
  "etag": "2142908f-65dc2aace8981",
  "file": "SDWA_latest_downloads.zip",
  "file_url": "https://echo.epa.gov/files/echodownloads/SDWA_latest_downloads.zip",
  "handoff": false,
  "handoff_note": "records_list serves pws, geographic_areas, service_areas straight from this zip by HTTP Range; other members are listed in `members` for a downstream download.",
  "last_modified": "Wed, 14 Oct 2026 01:15:30 GMT",
  "license_note": "US Government work; echo.epa.gov states no licence for the download files. Treat as public domain in the US and confirm with EPA before redistribution elsewh...",
  "members": [
    {
      "compressed_size": 12890804,
      "crc32": "c917b1d0",
      "fits_single_range": true,
      "local_header_offset": 0,
      "modified": "2026-10-13T20:38:24",
      "name": "SDWA_EVENTS_MILESTONES.csv",
      "table": null,
      "uncompressed_size": 78246888
    }
  ],
  "observed_at_ms": 1798437178482,
  "publication_id": "SDWA_latest_downloads.zip:2142908f-65dc2aace8981",
  "published_at": "2026-10-14T01:15:30Z",
  "record_count": null,
  "retrieved_at": "2026-12-28T05:52:58Z",
  "sdwis": {
    "database": "SDWIS",
    "extracted_on": "2026-10-07",
    "extracted_raw": "10/7/2026",
    "next_extract_on": "2027-01-13",
    "next_extract_raw": "1/13/2027",
    "source_url": "https://echo.epa.gov/resources/echo-data/about-the-data"
  },
  "size_bytes": 558010511,
  "tables": [
    "pws"
  ]
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Composite version identifier composed of the archive file name and the HTTP ETag. |
| `etag` | Upstream Apache HTTP ETag header value used to track file version changes. |
| `size_bytes` | Total size of the bulk archive file in bytes. |
| `file_url` | Direct HTTP download URL for the source zip archive on echo.epa.gov. |
| `handoff` | Boolean flag indicating whether the dataset must be downloaded directly downstream rather than read through record endpoints. |
| `members[].name` | The file name of an individual table file contained inside the zip archive. |
| `members[].crc32` | Hexadecimal CRC-32 checksum for the compressed member within the zip file. |
| `members[].uncompressed_size` | Uncompressed size of the member file in bytes. |
| `sdwis.next_extract_on` | Projected date of the next upstream SDWIS database extraction in YYYY-MM-DD format. |

### Notes

- The `dataset` parameter accepts aliases such as `sdwa`, `system_search`, `echo_exporter`, `npdes`, `rcra`, or any valid `.zip` file name from the ECHO download directory.
- ECHO does not publish cryptographic hashes; cache validation relies entirely on `etag`, `last_modified`, and `size_bytes`.
- To query individual rows from supported datasets like `sdwa`, use [echo-epa/water-systems-records-list](water-systems-records-list.md).
- Data comes from US EPA ECHO and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/echo-epa/water-systems-source-status.json`](../../../catalog/models/echo-epa/water-systems-source-status.json) · Store page: https://www.sandbase.ai/model/echo-epa/water-systems-source-status
