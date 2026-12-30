# NASA FIRMS active fire detections Records List API: pricing, parameters and code examples

`firms-modaps-eosdis-nasa/records-list` · data API · NASA FIRMS active fire detections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-firms-active-fire-detections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=firms-modaps-eosdis-nasa%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collect every current detection of a sensor for a window and region; walk regions instead of Global to keep 7d files small.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=firms-modaps-eosdis-nasa%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=firms-modaps-eosdis-nasa%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "firms-modaps-eosdis-nasa/records-list", "sensor": "suomi-npp-viirs-c2", "window": "24h"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('firms-modaps-eosdis-nasa/records-list', {'sensor': 'suomi-npp-viirs-c2', 'window': '24h'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("firms-modaps-eosdis-nasa/records-list", {
  "sensor": "suomi-npp-viirs-c2",
  "window": "24h"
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
	result, err := c.Run(ctx, "firms-modaps-eosdis-nasa/records-list", sandbase.Params{
		"sensor": "suomi-npp-viirs-c2",
		"window": "24h",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/firms-modaps-eosdis-nasa/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Maximum rows per page. Rows left in the fetched byte range are re-read on the next page.  |
| `cursor` | string |  | `next_cursor` from the previous page. Omit for the first page; a cursor from another file or sensor is rejected.  |
| `region` | string |  | Default Global. landsat only posts Canada and USA_contiguous_and_Hawaii.  |
| `sensor` | string | yes | Sensor.  |
| `window` | string | yes | Window.  |
| `page_bytes` | number |  | Bytes fetched per page (one Range request). Default 4 MiB.  |
| `summary_only` | boolean |  | Count the rows of the page without returning them (records is empty).  |

## Details

This API returns active fire detection records parsed from NASA FIRMS CSV files for a designated sensor, time window, and geographic region. Each request reads a byte range pinned to a specific file publication to prevent version mixing across pages. Requests require at least the `sensor` and `window` parameters.

### Use cases

- Ingest daily global fire detection points from Suomi NPP VIIRS into an environmental monitoring database.
- Count active fires across a specified region without downloading full data rows by enabling summary mode.
- Walk segmented geographical regions over a 7-day window to process fire data in smaller byte chunks.
- Verify source file checksums and publication timestamps to ensure reproducible tracking of fire activity.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/firms-modaps-eosdis-nasa/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"sensor": "suomi-npp-viirs-c2", "window": "24h"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous page. Omit for the first page; a cursor from another file or sensor is rejected. |
| `limit` | number | No | Maximum rows per page. Rows left in the fetched byte range are re-read on the next page. |
| `page_bytes` | number | No | Bytes fetched per page (one Range request). Default 4 MiB. |
| `region` | string | No | Default Global. landsat only posts Canada and USA_contiguous_and_Hawaii. |
| `sensor` | string | Yes | Sensor. |
| `summary_only` | boolean | No | Count the rows of the page without returning them (records is empty). |
| `window` | string | Yes | Window. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "columns": [
    "latitude"
  ],
  "count": 0,
  "next_cursor": null,
  "observed_at_ms": 1798476184087,
  "page": {
    "byte_end": 112,
    "byte_start": 0,
    "fetched_bytes": 112,
    "rows": 0,
    "sha256_verified": true
  },
  "publication": {
    "etag": "\"cb29b22195c2bf4c59156adbc524a594\"",
    "file_name": "SUOMI_VIIRS_C2_Global_24h.csv",
    "file_url": "https://firms.modaps.eosdis.nasa.gov/data/active_fire/suomi-npp-viirs-c2/csv/SUOMI_VIIRS_C2_Global_24h.csv",
    "publication_id": "SUOMI_VIIRS_C2_Global_24h.csv@fe0401e40606fd90dd4cf24dff508a93539089a4aecf701e2a3c85851fe9bf40",
    "published_at": "2026-11-12T15:49:29Z",
    "sha256": "fe0401e40606fd90dd4cf24dff508a93539089a4aecf701e2a3c85851fe9bf40",
    "size_bytes": 112
  },
  "records": [],
  "region": "Global",
  "retrieved_at": "2026-12-28T16:43:04Z",
  "sensor": "suomi-npp-viirs-c2",
  "window": "24h"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `columns[]` | Column names included in the data file, such as coordinates and brightness temperatures. |
| `count` | Number of detection records returned in the current page. |
| `next_cursor` | Opaque pagination token encoding the next byte offset and file publication hash, or null if all bytes are read. |
| `page.fetched_bytes` | Number of raw bytes retrieved from the source file in this request. |
| `page.sha256_verified` | True if the full file was read in this page and matched the expected SHA-256 hash, otherwise false. |
| `publication.file_name` | Name of the published NASA FIRMS active-fire CSV file. |
| `publication.published_at` | UTC timestamp in ISO 8601 format showing when NASA FIRMS published this file version. |
| `retrieved_at` | UTC timestamp in ISO 8601 format showing when the file data was retrieved. |

### Notes

- Pagination is byte-range based; pass `next_cursor` to continue, but if the file updates mid-walk, subsequent calls fail with issue code `publication_changed`.
- Setting `summary_only` to `true` returns byte and row counts for the slice without populating the `records` array.
- The `region` defaults to `Global`, though sensors such as `landsat` only support `Canada` and `USA_contiguous_and_Hawaii`.
- To query spatial subsets instead of entire regional files, consider [firms-modaps-eosdis-nasa/fires-area](fires-area.md).
- Data comes from NASA FIRMS active fire detections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/firms-modaps-eosdis-nasa/records-list.json`](../../../catalog/models/firms-modaps-eosdis-nasa/records-list.json) · Store page: https://www.sandbase.ai/model/firms-modaps-eosdis-nasa/records-list
