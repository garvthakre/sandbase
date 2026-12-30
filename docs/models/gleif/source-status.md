# GLEIF Source Status API: pricing, parameters and code examples

`gleif/source-status` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Cheap version check of the GLEIF Golden Copy: the latest publication (publication_id, published_at), and for lei2 (Level 1), rr (Level 2) and repex (reporting exceptions) the full and delta (IntraDay, LastDay,…

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/source-status", {});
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
	result, err := c.Run(ctx, "gleif/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gleif/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `filetype` | string |  | Restrict to one filetype (posts/{filetype}/latest). Default: all three.  |

## Details

Returns status and metadata for the latest GLEIF Golden Copy publication files across Level 1 records (lei2), relationship records (rr), and reporting exceptions (repex). Each dataset includes download URLs, uncompressed record counts, byte sizes, and fetch limit flags for full archives and time-window deltas in CSV, JSON, and XML formats. The request optionally accepts a specific file type filter.

### Use cases

- Check for newly published GLEIF Golden Copy releases before triggering pipeline updates.
- Obtain direct download links for intraday, daily, weekly, or monthly delta files.
- Verify record counts and archive byte sizes for Level 1, Level 2, and exception datasets.
- Determine whether a file fits the 32 MiB fetch threshold or requires a direct download hand-off.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `filetype` | string | No | Restrict to one filetype (posts/{filetype}/latest). Default: all three. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "content_hash": null,
  "fetch_cap_bytes": 33554432,
  "files": {
    "lei2": {
      "cdf_version": "LEI_3.1",
      "deltas": {
        "IntraDay": "...",
        "LastDay": "...",
        "LastMonth": "...",
        "LastWeek": "..."
      },
      "full": {
        "csv": "...",
        "json": "...",
        "xml": "..."
      },
      "handoff_reason": "Level 1 full copy (~480 MB zipped, 3.4M records x 338 columns) exceeds the 32 MiB per-fetch cap and the per-call time budget many times over; download the fi...",
      "list_supported": false,
      "record_count": 3541103
    },
    "repex": {
      "cdf_version": "REPEX_2.1",
      "deltas": {
        "IntraDay": "...",
        "LastDay": "...",
        "LastMonth": "...",
        "LastWeek": "..."
      },
      "full": {
        "csv": "...",
        "json": "...",
        "xml": "..."
      },
      "handoff_reason": "repex full copy (~60 MB zipped, 6.4M records) exceeds the 32 MiB per-fetch cap; download the file URL directly and use records_changes for deltas",
      "list_supported": false,
      "record_count": 6575040
    },
    "rr": {
      "cdf_version": "RR_2.1",
      "deltas": {
        "IntraDay": "...",
        "LastDay": "...",
        "LastMonth": "...",
        "LastWeek": "..."
      },
      "full": {
        "csv": "...",
        "json": "...",
        "xml": "..."
      },
      "handoff_reason": null,
      "list_supported": true,
      "record_count": 496371
    }
  },
  "observed_at_ms": 1798441632694,
  "publication_id": "20261228-0000",
  "published_at": "2026-12-28T00:00:00Z",
  "retrieved_at": "2026-12-28T07:07:12Z",
  "source_url": "https://goldencopy.gleif.org/api/v2/golden-copies/publishes/latest"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `content_hash` | Cryptographic hash of the content, which is null because the publisher does not provide checksums. |
| `fetch_cap_bytes` | Maximum file size in bytes (33,554,432 bytes, or 32 MiB) allowed for inline system fetching. |
| `files.lei2.cdf_version` | Common Data Format version used by the file, such as LEI_3.1 or RR_2.1. |
| `files.lei2.record_count` | Total number of entity records contained in the full dataset. |
| `files.lei2.list_supported` | Boolean flag indicating whether the dataset can be served via standard record listing endpoints. |
| `files.lei2.handoff_reason` | Text explanation describing why full file downloads exceed the system fetch cap and require direct retrieval. |
| `files.lei2.deltas.IntraDay.csv.url` | Direct download URL pointing to the zipped delta archive for the specified format and timeframe. |
| `files.lei2.deltas.IntraDay.csv.size_bytes` | Compressed archive size expressed as an integer count of bytes. |
| `files.lei2.deltas.IntraDay.csv.fits_fetch_cap` | Boolean indicating if the archive size is smaller than or equal to fetch_cap_bytes. |

### Notes

- Use the `filetype` parameter to restrict results to a single dataset (`lei2`, `rr`, or `repex`); omitting it returns metadata for all three.
- Full copies of `lei2` and `repex` exceed the 32 MiB limit (`fits_fetch_cap` is false), requiring direct download via their provided URLs rather than through inline listing APIs.
- To query individual delta records without downloading raw archives, check delta endpoints such as [gleif/records-changes](records-changes.md) or browse relationship data using [gleif/records-list](records-list.md).
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/source-status.json`](../../../catalog/models/gleif/source-status.json) · Store page: https://www.sandbase.ai/model/gleif/source-status
