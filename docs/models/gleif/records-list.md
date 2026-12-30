# GLEIF Records List API: pricing, parameters and code examples

`gleif/records-list` · data API · GLEIF · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/gleif.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=gleif%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

The full current Level 2 (rr, 'who owns whom') relationship list from the Golden Copy rr CSV zip, paginated with a cursor pinned to one publication.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=gleif%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "gleif/records-list"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('gleif/records-list', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("gleif/records-list", {});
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
	result, err := c.Run(ctx, "gleif/records-list", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/gleif/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `cursor` | string |  | Opaque continuation from the previous page (pins publication, file, ETag and row offset).  |
| `filetype` | string |  | Only rr (Level 2) fits; lei2 and repex full copies are hand-offs from source_status.  |
| `page_size` | number |  | Page size.  |
| `publication_id` | string |  | Pin an explicit publication (YYYYMMDD-HHMM, e.g. 20261017-1600). Default: latest. Pattern: ^[0-9]{8}-[0-9]{4}$.  |

## Details

This API returns paginated Level 2 corporate relationship records from GLEIF Golden Copy relationship files. It provides entity hierarchy data such as parent companies, subfunds, and fund managers. Requests accept an optional publication identifier, page size, file type, and a continuation cursor.

### Use cases

- Ingesting the full global tree of Legal Entity Identifier (LEI) corporate ownership relationships into a graph database.
- Auditing historical ownership snapshots by querying against specific pinned publication IDs.
- Tracking fund-to-manager relationships and umbrella fund structures across financial institutions.
- Monitoring changes in corporate relationship registration statuses such as active or lapsed links.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/gleif/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | Opaque continuation from the previous page (pins publication, file, ETag and row offset). |
| `filetype` | string | No | Only rr (Level 2) fits; lei2 and repex full copies are hand-offs from source_status. |
| `page_size` | number | No | Page size. |
| `publication_id` | string | No | Pin an explicit publication (YYYYMMDD-HHMM, e.g. 20261017-1600). Default: latest. Pattern: ^[0-9]{8}-[0-9]{4}$. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "api_url": "https://goldencopy.gleif.org/api/v2/golden-copies/publishes/rr/latest",
  "columns": [
    "Relationship.StartNode.NodeID"
  ],
  "delta": "GoldenCopy",
  "file": {
    "etag": "\"178c913-663a793f251c6\"",
    "record_count": 496371,
    "size_bytes": 24693011,
    "url": "https://goldencopy.gleif.org/storage/golden-copy-files/2026/12/28/1318655/20261228-0000-gleif-goldencopy-rr-golden-copy.csv.zip"
  },
  "filetype": "rr",
  "next_row_offset": 200,
  "observed_at_ms": 1798441629264,
  "publication_id": "20261228-0000",
  "published_at": "2026-12-28T00:00:00Z",
  "records": [
    {
      "deleted_at": null,
      "fields": {
        "Registration.InitialRegistrationDate": "2022-11-14T09:59:48.000Z",
        "Registration.LastUpdateDate": "2025-04-19T13:30:05.472Z",
        "Registration.ManagingLOU": "5493001KJTIIGC8Y1R12",
        "Registration.NextRenewalDate": "2025-04-18T15:48:53.604Z",
        "Registration.RegistrationStatus": "LAPSED",
        "Registration.ValidationDocuments": "SUPPORTING_DOCUMENTS",
        "Registration.ValidationReference": "https://www.sec.gov/Archives/edgar/data/722574/000072257422000127/filing4699.htm",
        "Registration.ValidationSources": "FULLY_CORROBORATED",
        "Relationship.EndNode.NodeID": "5493001Z012YSB2A0K51",
        "Relationship.EndNode.NodeIDType": "LEI",
        "Relationship.Period.1.periodType": "RELATIONSHIP_PERIOD",
        "Relationship.Period.1.startDate": "2012-11-29T00:00:00.000Z",
        "Relationship.RelationshipStatus": "ACTIVE",
        "Relationship.RelationshipType": "IS_FUND-MANAGED_BY",
        "Relationship.StartNode.NodeID": "001GPB6A9XPE8XJICC14",
        "Relationship.StartNode.NodeIDType": "LEI"
      },
      "publication_id": "20261228-0000",
      "retrieved_at": "2026-12-28T07:07:08Z",
      "source_record_id": "001GPB6A9XPE8XJICC14|IS_FUND-MANAGED_BY|5493001Z012YSB2A0K51",
      "source_url": "https://goldencopy.gleif.org/storage/golden-copy-files/2026/12/28/1318655/20261228-0000-gleif-goldencopy-rr-golden-copy.csv.zip"
    }
  ],
  "retrieved_at": "2026-12-28T07:07:08Z",
  "row_offset": 0,
  "source_url": "https://goldencopy.gleif.org/storage/golden-copy-files/2026/12/28/1318655/20261228-0000-gleif-goldencopy-rr-golden-copy.csv.zip"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `publication_id` | Identifier of the publication snapshot formatted as YYYYMMDD-HHMM. |
| `file.record_count` | Total count of relationship rows contained in the publication archive. |
| `file.size_bytes` | Total size of the compressed publication file in bytes. |
| `next_row_offset` | Zero-based row index indicating where the next page of records begins. |
| `records[].source_record_id` | Unique pipe-delimited identifier combining the start node LEI, relationship type, and end node LEI. |

### Notes

- Pagination state is tracked using the opaque `cursor` parameter, which pins the publication, file, and row offset.
- If `publication_id` is omitted, requests follow the latest release; if a new publication appears mid-pagination, calls fail with a publication_changed error.
- This endpoint only serves `rr` (Level 2 relationship) records; access to full `lei2` and `repex` archives is available via [gleif/source-status](source-status.md).
- Data comes from GLEIF and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/gleif/records-list.json`](../../../catalog/models/gleif/records-list.json) · Store page: https://www.sandbase.ai/model/gleif/records-list
