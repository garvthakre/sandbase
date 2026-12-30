# MobilityData Mobility Database Records List API: pricing, parameters and code examples

`mobilitydatabase/records-list` · data API · MobilityData Mobility Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mobilitydata-mobility-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mobilitydatabase%2Frecords-list#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Collect stops, routes, trips, stop_times, shapes or calendars for a feed found with feeds_search; follow next_cursor until null.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mobilitydatabase%2Frecords-list#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mobilitydatabase%2Frecords-list#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mobilitydatabase/records-list", "feed_id": "mdb-292", "table": "agency"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mobilitydatabase/records-list', {'feed_id': 'mdb-292', 'table': 'agency'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mobilitydatabase/records-list", {
  "feed_id": "mdb-292",
  "table": "agency"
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
	result, err := c.Run(ctx, "mobilitydatabase/records-list", sandbase.Params{
		"feed_id": "mdb-292",
		"table": "agency",
	})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mobilitydatabase/records-list` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `limit` | number |  | Rows per page; default 100.  |
| `table` | string | yes | Table.  |
| `cursor` | string |  | `next_cursor` from the previous page. Carries feed, table, dataset id, zip SHA-256 and row offset; a cursor for another feed or table is invalid_input.  |
| `feed_id` | string | yes | Catalog feed id such as mdb-292.  |

## Details

This endpoint returns rows from a specific GTFS table extracted from a transit feed's published zip archive. It requires a catalog feed identifier and table name, with optional cursor and limit parameters for pagination. All cell values are delivered as plain text strings, preserving non-standard time representations such as hours past 24:00.

### Use cases

- Retrieve all transit stops and their coordinates for a feed found using feeds search.
- Extract agency metadata including contact emails, timezones, and URLs from the agency table.
- Collect route definitions and service patterns for a public transit system.
- Page through shape and trip records to reconstruct geographic transit paths.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mobilitydatabase/records-list" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"feed_id": "mdb-292", "table": "agency"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `cursor` | string | No | `next_cursor` from the previous page. Carries feed, table, dataset id, zip SHA-256 and row offset; a cursor for another feed or table is invalid_input. |
| `feed_id` | string | Yes | Catalog feed id such as mdb-292. |
| `limit` | number | No | Rows per page; default 100. |
| `table` | string | Yes | Table. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "catalog_hash": "0fee0b84cb8ef94d3320ae679f592648625efd3d2a412b53bceb48ab696d6a93",
  "columns": [
    "agency_id"
  ],
  "content_hash": "0fee0b84cb8ef94d3320ae679f592648625efd3d2a412b53bceb48ab696d6a93",
  "dataset_id": "mdb-292-202607090048",
  "feed_id": "mdb-292",
  "handoff": null,
  "next_cursor": null,
  "observed_at_ms": 1798473257626,
  "offset": 0,
  "producer_url": "https://www.mountainline.com/files/MUTD_GTFS.zip",
  "publication_id": "mdb-292-202607090048",
  "record_count": 1,
  "records": [
    {
      "fields": {
        "agency_email": "info@mountainline.com",
        "agency_fare_url": "",
        "agency_id": "1",
        "agency_lang": "en",
        "agency_name": "Missoula Urban Transportation District",
        "agency_phone": "(406) 721-3333",
        "agency_timezone": "America/Denver",
        "agency_url": "https://mountainline.com"
      },
      "key": "1",
      "publication_id": "mdb-292-202607090048",
      "retrieved_at": "2026-12-28T15:54:17Z",
      "row_number": 1,
      "source_record_id": "mdb-292:mdb-292-202607090048:agency:1",
      "source_url": "https://www.mountainline.com/files/MUTD_GTFS.zip"
    }
  ],
  "retrieved_at": "2026-12-28T15:54:17Z",
  "source_url": "https://www.mountainline.com/files/MUTD_GTFS.zip",
  "table": "agency"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `columns[]` | Column header names present in the requested GTFS table. |
| `content_hash` | SHA-256 checksum of the source GTFS zip archive. |
| `dataset_id` | Unique snapshot identifier combining the feed ID and publication timestamp. |
| `handoff` | Object with direct download details if the archive exceeds 32 MiB or requires authentication, otherwise null. |
| `next_cursor` | Opaque pagination string containing the dataset ID, SHA-256 hash, and row offset, or null if on the last page. |
| `record_count` | Number of row records included in the current response page. |
| `records[].fields` | Key-value map of column names to raw text values for the row. |
| `records[].key` | Primary key identifier for the row within the table. |
| `records[].row_number` | One-based sequential row index within the source GTFS file. |

### Notes

- Locate valid `feed_id` values using [mobilitydatabase/feeds-search](feeds-search.md) before querying specific tables.
- Paginate by providing the `next_cursor` value into the `cursor` request parameter; cursors are pinned to the archive hash and will fail if the upstream file changes between requests.
- Archives over 32 MiB, feeds requiring API keys, or feeds without direct producer URLs return an empty `records` array and provide archive details in `handoff`.
- Table data values are always returned as strings, including timestamps that extend beyond 24:00.
- Data comes from MobilityData Mobility Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mobilitydatabase/records-list.json`](../../../catalog/models/mobilitydatabase/records-list.json) · Store page: https://www.sandbase.ai/model/mobilitydatabase/records-list
