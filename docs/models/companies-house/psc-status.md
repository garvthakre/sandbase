# Companies House PSC Status API: pricing, parameters and code examples

`companies-house/psc-status` · data API · Companies House · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/companies-house.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=companies-house%2Fpsc-status#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Before loading or refreshing a copy of the whole PSC register, to learn which daily snapshot is current, fetch its part files elsewhere and check the totals.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=companies-house%2Fpsc-status#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=companies-house%2Fpsc-status#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "companies-house/psc-status"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('companies-house/psc-status', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("companies-house/psc-status", {});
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
	result, err := c.Run(ctx, "companies-house/psc-status", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/companies-house/psc-status` with the body above minus `model`.

## Details

This endpoint returns metadata and download URLs for the current bulk snapshot of the Companies House Persons with Significant Control (PSC) register. It provides checksums, sizes, and file URLs for both the full archive and multi-part archives, alongside high-level register totals. The request takes no parameters.

### Use cases

- Check whether a new daily bulk PSC snapshot is available before initiating large pipeline downloads.
- Retrieve download links, byte counts, and ETags for multi-part PSC archive files to orchestrate parallel downloads.
- Validate loaded PSC database records against official totals for persons of significant control, statements, and exemptions.
- Determine when to run full database refreshes rather than individual company lookups.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/companies-house/psc-status" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "full_snapshot": {
    "etag": "c6bf84a64ba02ce3c71a7ea8c0778604-320",
    "file_url": "https://download.companieshouse.gov.uk/persons-with-significant-control-snapshot-2026-12-12.zip",
    "last_modified": "Sat, 12 Dec 2026 07:28:24 GMT",
    "size_bytes": 2682181219
  },
  "generated_at": "2026-12-12T07:11:38Z",
  "latest_part": {
    "entry_name": "psc-snapshot-2026-12-12_33of33.txt",
    "etag": "9e781370cf4a34e7ee092516a8996113-2",
    "file_url": "https://download.companieshouse.gov.uk/psc-snapshot-2026-12-12_33of33.zip",
    "index": 33,
    "last_modified": "Sat, 12 Dec 2026 07:28:23 GMT",
    "record_count": 249152,
    "size_bytes": 16395248,
    "uncompressed_bytes": 86730063
  },
  "observed_at_ms": 1797128937035,
  "page_last_updated": "12/12/2026 07:28hrs",
  "part_count": 33,
  "parts": [
    {
      "etag": "b8f8b7065cb58c3bc8570f82ca86fdb3-11",
      "file_url": "https://download.companieshouse.gov.uk/psc-snapshot-2026-12-12_1of33.zip",
      "index": 1,
      "last_modified": "Sat, 12 Dec 2026 07:21:09 GMT",
      "size_bytes": 86635945
    }
  ],
  "publication_id": "2026-12-12:9e781370cf4a34e7ee092516a8996113-2",
  "retrieved_at": "2026-12-13T02:28:57Z",
  "snapshot_date": "2026-12-12",
  "source_url": "https://download.companieshouse.gov.uk/en_pscdata.html",
  "totals": {
    "exemptions_count": 109,
    "generated_at": "2026-12-12T07:11:38Z",
    "persons_of_significant_control_count": 15306484,
    "statements_count": 942559
  }
}
```

### Response fields

| Field | Meaning |
|---|---|
| `snapshot_date` | The date of the snapshot release in YYYY-MM-DD format. |
| `publication_id` | A unique composite identifier for the release, combining the snapshot date and the ETag of the final part. |
| `full_snapshot.file_url` | The direct HTTP URL to download the complete, single-file ZIP archive of the PSC snapshot. |
| `full_snapshot.size_bytes` | The compressed size of the full single-file ZIP archive in bytes. |
| `part_count` | The total number of partitioned ZIP files that make up the multi-part snapshot. |
| `parts[].file_url` | The direct HTTP URL to download an individual partitioned ZIP file. |
| `latest_part.record_count` | The number of individual PSC records contained within the final archive part file. |
| `totals.persons_of_significant_control_count` | The total count of active persons of significant control across the entire register snapshot. |
| `totals.statements_count` | The total count of PSC statements registered across all entities in the snapshot. |

### Notes

- This endpoint accepts an empty JSON request body and requires no path or query parameters.
- The API supplies file URLs and HTTP validators for bulk files but does not stream the full multi-gigabyte archive files directly.
- For live, company-specific ownership queries rather than bulk dumps, use the [companies-house/persons-with-significant-control](persons-with-significant-control.md) API.
- Data comes from Companies House and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/companies-house/psc-status.json`](../../../catalog/models/companies-house/psc-status.json) · Store page: https://www.sandbase.ai/model/companies-house/psc-status
