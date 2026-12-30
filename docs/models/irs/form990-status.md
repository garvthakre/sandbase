# IRS Form990 Status API: pricing, parameters and code examples

`irs/form990-status` · data API · IRS · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/irs.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=irs%2Fform990-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before form990_list to learn the batch ids of a year, or between runs to see whether a new monthly batch appeared (publication_id changes).

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fform990-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=irs%2Fform990-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "irs/form990-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('irs/form990-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("irs/form990-status", {});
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
	result, err := c.Run(ctx, "irs/form990-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/irs/form990-status` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `year` | number |  | Filing year (the OBJECT_ID's first four digits, the directory under /pub/epostcard/990/xml/). Omitted: the latest year on the downloads page.  |

## Details

The IRS Form990 Status API returns release metadata and file-level HTTP headers for Form 990 e-file XML zip archives and index CSVs for a target filing year. It requires an optional tax year parameter and defaults to the most recent year available on the IRS downloads page.

### Use cases

- Check whether a new monthly Form 990 batch has been published before triggering full download pipelines.
- Retrieve the current list of available XML zip archive URLs and batch identifiers for a specific tax year.
- Detect remote file updates by tracking changes to the top-level publication identifier and individual batch ETags.
- Inspect the file size and HTTP metadata of the yearly index CSV file prior to parsing.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/irs/form990-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `year` | number | No | Filing year (the OBJECT_ID's first four digits, the directory under /pub/epostcard/990/xml/). Omitted: the latest year on the downloads page. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "batch_count": 15,
  "batches": [
    {
      "batch": "2026_TEOS_XML_01A",
      "content_type": "application/zip",
      "etag": "6b2430ef-442f787",
      "last_modified": "2026-12-17T18:58:55Z",
      "publication_id": "2026_TEOS_XML_01A@6b2430ef-442f787",
      "size_bytes": 71497607,
      "url": "https://apps.irs.gov/pub/epostcard/990/xml/2026/2026_TEOS_XML_01A.zip"
    }
  ],
  "content_hash_note": "IRS posts no checksums; the per-file ETag is the version signal and each zip member carries its CRC32.",
  "downloads_url": "https://www.irs.gov/charities-non-profits/form-990-series-downloads",
  "index": {
    "content_type": "text/plain",
    "etag": "6b24313d-4fcdb1d",
    "last_modified": "2026-12-17T19:00:13Z",
    "size_bytes": 83680029,
    "url": "https://apps.irs.gov/pub/epostcard/990/xml/2026/index_2026.csv"
  },
  "latest_year": 2026,
  "license_note": "No licence statement on the downloads page; works of the US federal government are not subject to copyright (17 USC 105).",
  "publication_id": "2026/2026_TEOS_XML_11D@6b243137-139298f6",
  "published_at": "2026-12-17T19:00:07Z",
  "retrieved_at": "2026-12-28T06:58:03Z",
  "total_size_bytes": 4332586500,
  "year": 2026
}
```

### Response fields

| Field | Meaning |
|---|---|
| `year` | The four-digit filing year corresponding to the returned batches and index file. |
| `publication_id` | A compound version string combining the latest batch name and its ETag to represent the overall release state. |
| `batch_count` | The total number of XML zip batches available for the specified year. |
| `total_size_bytes` | The combined size of all XML zip archive batches for the year, in bytes. |
| `batches[].batch` | The unique name identifying the specific monthly or release archive batch. |
| `batches[].etag` | The HTTP ETag header value for the batch zip file, serving as its version check. |
| `batches[].url` | The direct HTTPS download URL for the batch zip archive. |
| `batches[].size_bytes` | The uncompressed or archive transfer size of the batch zip file, in bytes. |
| `index.url` | The direct HTTPS download URL for the year's master index CSV file. |
| `index.last_modified` | The ISO 8601 UTC timestamp reporting when the index CSV was last modified on the host. |

### Notes

- Provide `year` as a numeric four-digit integer; if omitted, the endpoint defaults to the latest filing year available on the IRS site.
- ETags serve as the primary version indicators because the upstream host does not publish file checksums.
- Use this status check before querying [irs/form990-list](form990-list.md) to discover current batch identifiers.
- Data comes from IRS and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/irs/form990-status.json`](../../../catalog/models/irs/form990-status.json) · Store page: https://www.sandbase.ai/model/irs/form990-status
