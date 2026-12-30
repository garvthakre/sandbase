# NASA FIRMS active fire detections Source Status API: pricing, parameters and code examples

`firms-modaps-eosdis-nasa/source-status` · data API · NASA FIRMS active fire detections · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/nasa-firms-active-fire-detections.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=firms-modaps-eosdis-nasa%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before paging a file with records_list, or on a schedule, to see whether a file was republished (sha256 changed) without downloading it.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=firms-modaps-eosdis-nasa%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=firms-modaps-eosdis-nasa%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "firms-modaps-eosdis-nasa/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('firms-modaps-eosdis-nasa/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("firms-modaps-eosdis-nasa/source-status", {});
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
	result, err := c.Run(ctx, "firms-modaps-eosdis-nasa/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/firms-modaps-eosdis-nasa/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `region` | string |  | File region stem (from /api/coordinates/all). Default Global.  |
| `sensor` | string |  | File family (path segment under /data/active_fire/). Omitted: every sensor that posts the region (landsat only posts Canada and USA_contiguous_and_Hawaii).  |
| `window` | string |  | Rolling window of the file. Omitted: all three.  |

## Details

This API returns metadata and checksums for NASA FIRMS active-fire CSV files across specified regions, sensors, and time windows without downloading the files themselves. It provides file identifiers, URLs, byte sizes, publication timestamps, and SHA-256 hashes. Requests accept optional filter parameters for region, sensor family, and rolling time window.

### Use cases

- Poll for updates on a fixed schedule to detect when active fire data files have been republished.
- Check SHA-256 checksums prior to querying [firms-modaps-eosdis-nasa/records-list](records-list.md) to avoid processing unchanged files.
- Verify file sizes and URLs for automated downstream data ingestion pipelines.
- Audit publication timestamps across multiple sensors to determine data freshness.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/firms-modaps-eosdis-nasa/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `region` | string | No | File region stem (from /api/coordinates/all). Default Global. |
| `sensor` | string | No | File family (path segment under /data/active_fire/). Omitted: every sensor that posts the region (landsat only posts Canada and USA_contiguous_and_Hawaii). |
| `window` | string | No | Rolling window of the file. Omitted: all three. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "count": 12,
  "files": [
    {
      "etag": "\"cb29b22195c2bf4c59156adbc524a594\"",
      "file_name": "SUOMI_VIIRS_C2_Global_24h.csv",
      "file_url": "https://firms.modaps.eosdis.nasa.gov/data/active_fire/suomi-npp-viirs-c2/csv/SUOMI_VIIRS_C2_Global_24h.csv",
      "md5": "cb29b22195c2bf4c59156adbc524a594",
      "publication_id": "SUOMI_VIIRS_C2_Global_24h.csv@fe0401e40606fd90dd4cf24dff508a93539089a4aecf701e2a3c85851fe9bf40",
      "published_at": "2026-11-12T15:49:29Z",
      "region": "Global",
      "sensor": "suomi-npp-viirs-c2",
      "sha256": "fe0401e40606fd90dd4cf24dff508a93539089a4aecf701e2a3c85851fe9bf40",
      "size_bytes": 112,
      "window": "24h"
    }
  ],
  "observed_at_ms": 1798476184911,
  "region": "Global",
  "retrieved_at": "2026-12-28T16:43:04Z",
  "source": "NASA FIRMS"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `count` | Total number of CSV files matching the requested query filters. |
| `files[].file_name` | The standard file name of the active-fire CSV. |
| `files[].file_url` | The direct HTTPS download URL for the active-fire CSV file. |
| `files[].publication_id` | Unique version identifier formed by combining the file name and its SHA-256 hash. |
| `files[].published_at` | The Last-Modified timestamp of the file formatted as an ISO 8601 UTC string. |
| `files[].sha256` | SHA-256 cryptographic hash of the file contents used for change detection. |
| `files[].size_bytes` | File payload size measured in bytes. |
| `files[].window` | Rolling time window represented by the file, such as 24h, 48h, or 7d. |
| `retrieved_at` | ISO 8601 UTC timestamp recording when the status check was executed. |

### Notes

- Omitting the 'region' parameter defaults to 'Global', while omitting 'sensor' or 'window' returns all available matching combinations.
- This endpoint performs a header check only and does not return row counts or individual fire detection records.
- To read the records contained within a file once a hash changes, query [firms-modaps-eosdis-nasa/records-list](records-list.md).
- Data comes from NASA FIRMS active fire detections and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/firms-modaps-eosdis-nasa/source-status.json`](../../../catalog/models/firms-modaps-eosdis-nasa/source-status.json) · Store page: https://www.sandbase.ai/model/firms-modaps-eosdis-nasa/source-status
