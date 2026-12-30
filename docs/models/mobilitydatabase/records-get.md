# MobilityData Mobility Database Records Get API: pricing, parameters and code examples

`mobilitydatabase/records-get` · data API · MobilityData Mobility Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mobilitydata-mobility-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mobilitydatabase%2Frecords-get#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Fetch one stop, route, trip or calendar entry when its id is known.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mobilitydatabase%2Frecords-get#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mobilitydatabase%2Frecords-get#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mobilitydatabase/records-get", "feed_id": "mdb-292", "key": "1", "table": "agency"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mobilitydatabase/records-get', {'feed_id': 'mdb-292', 'key': '1', 'table': 'agency'})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mobilitydatabase/records-get", {
  "feed_id": "mdb-292",
  "key": "1",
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
	result, err := c.Run(ctx, "mobilitydatabase/records-get", sandbase.Params{
		"feed_id": "mdb-292",
		"key": "1",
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

Same call via the path form: `POST /v1/api/mobilitydatabase/records-get` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `key` | string | yes | The row's GTFS key, exactly as published.  |
| `table` | string | yes | Table.  |
| `feed_id` | string | yes | Feed id.  |

## Details

This API retrieves a single row from a GTFS table using its primary GTFS identifier. It requires a feed identifier, the GTFS table name, and the exact row key. The response returns the raw row fields alongside feed provenance and dataset version metadata.

### Use cases

- Look up agency contact information and operational timezone using an agency_id.
- Fetch specific stop coordinates, names, and wheelchair accessibility details by stop_id.
- Retrieve route attributes including route type and color using a route_id.
- Inspect calendar schedule overrides using composite keys formatted as service_id:date.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mobilitydatabase/records-get" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"feed_id": "mdb-292", "key": "1", "table": "agency"}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `feed_id` | string | Yes | Feed id. |
| `key` | string | Yes | The row's GTFS key, exactly as published. |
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
  "observed_at_ms": 1798473257254,
  "producer_url": "https://www.mountainline.com/files/MUTD_GTFS.zip",
  "publication_id": "mdb-292-202607090048",
  "record": {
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
    "retrieved_at": "2026-12-28T15:54:16Z",
    "row_number": 1,
    "source_record_id": "mdb-292:mdb-292-202607090048:agency:1",
    "source_url": "https://www.mountainline.com/files/MUTD_GTFS.zip"
  },
  "retrieved_at": "2026-12-28T15:54:16Z",
  "source_url": "https://www.mountainline.com/files/MUTD_GTFS.zip",
  "table": "agency"
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_id` | Identifier of the transit feed. |
| `table` | Name of the queried GTFS table, such as agency, stops, or routes. |
| `dataset_id` | Identifier of the specific feed publication snapshot containing the record. |
| `observed_at_ms` | Unix epoch timestamp in milliseconds when the dataset was observed. |
| `columns[]` | List of column names present in the source GTFS table. |
| `record.key` | The exact GTFS key used to look up the row. |
| `record.fields` | Key-value map containing the raw GTFS field names and values for this row. |
| `record.row_number` | One-based integer index of the row inside the GTFS text file. |
| `record.retrieved_at` | ISO 8601 UTC timestamp indicating when the record was ingested. |

### Notes

- Composite keys require colon-separated values as published in the feed, such as trip_id:stop_sequence, shape_id:shape_pt_sequence, or service_id:date.
- Values in record.fields are raw string values extracted from the source text files, where omitted values appear as empty strings.
- To retrieve multiple rows or browse full tables, use [mobilitydatabase/records-list](records-list.md).
- Data comes from MobilityData Mobility Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mobilitydatabase/records-get.json`](../../../catalog/models/mobilitydatabase/records-get.json) · Store page: https://www.sandbase.ai/model/mobilitydatabase/records-get
