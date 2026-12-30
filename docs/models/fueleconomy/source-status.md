# fueleconomy.gov vehicle fuel economy Source Status API: pricing, parameters and code examples

`fueleconomy/source-status` · data API · fueleconomy.gov vehicle fuel economy · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/fueleconomy-gov-vehicle-fuel-economy.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=fueleconomy%2Fsource-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before a collection run, to decide whether records_list needs to run again; with fetch_file for the content hash and record count.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=fueleconomy%2Fsource-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=fueleconomy%2Fsource-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "fueleconomy/source-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('fueleconomy/source-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("fueleconomy/source-status", {});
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
	result, err := c.Run(ctx, "fueleconomy/source-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/fueleconomy/source-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `dataset` | string |  | Which publication: the vehicles file (default) or the emissions file.  |
| `fetch_file` | boolean |  | Download the 2.2 MB zip to compute content_hash, record_count, id and year ranges (default false).  |

## Details

Cheap version check of a dataset file: HEAD vehicles.csv.zip (or emissions.csv.zip) for publication id, Last-Modified, ETag, size and the file inventory; with fetch_file the zip is downloaded to compute its SHA-256 and row count.

### When to use

Before a collection run, to decide whether records_list needs to run again; with fetch_file for the content hash and record count.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/fueleconomy/source-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `dataset` | string | No | Which publication: the vehicles file (default) or the emissions file. |
| `fetch_file` | boolean | No | Download the 2.2 MB zip to compute content_hash, record_count, id and year ranges (default false). |

### Example response

Example response published by the data provider, trimmed: lists keep their first item and long strings are cut.

```json
{
  "changes_feed": "none: the publisher posts whole-file replacements; per-record modifiedOn is a record timestamp, not a delta feed",
  "columns": null,
  "content_hash": null,
  "content_type": "application/x-zip-compressed",
  "dataset": "vehicles",
  "documentation_url": "https://www.fueleconomy.gov/feg/ws/index.shtml",
  "download_page": "https://www.fueleconomy.gov/feg/download.shtml",
  "etag": "6637174b4b50dd1:0",
  "file_url": "https://www.fueleconomy.gov/feg/epadata/vehicles.csv.zip",
  "files": [
    {
      "format": "zip(csv)",
      "name": "vehicles.csv.zip",
      "url": "https://www.fueleconomy.gov/feg/epadata/vehicles.csv.zip"
    }
  ],
  "hash_source": null,
  "id_max": null,
  "id_min": null,
  "inflated_bytes": null,
  "licence": "US federal government work; the download page states no licence",
  "member": null,
  "observed_at_ms": 1792358466059,
  "publication_id": "vehicles:2026-09-29:6637174b4b50dd1:0",
  "published_at": "2026-09-29T19:47:00Z",
  "record_count": null,
  "retrieved_at": "2026-10-18T21:21:05Z",
  "size": 2212193,
  "year_max": null,
  "year_min": null
}
```

### Notes

- Data comes from fueleconomy.gov vehicle fuel economy and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/fueleconomy/source-status.json`](../../../catalog/models/fueleconomy/source-status.json) · Store page: https://www.sandbase.ai/model/fueleconomy/source-status
