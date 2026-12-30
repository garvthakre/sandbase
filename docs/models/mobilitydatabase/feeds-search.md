# MobilityData Mobility Database Feeds Search API: pricing, parameters and code examples

`mobilitydatabase/feeds-search` · data API · MobilityData Mobility Database · callable with one SandBase API key from curl, Python, TypeScript and Go.

[Platform directory](../../../docs/platforms/mobilitydata-mobility-database.md) · [Browse by type](../../../docs/INDEX.md#api) · [Check current pricing with the CLI](https://sandbaseai.github.io/cli/?model=mobilitydatabase%2Ffeeds-search#inspect)

**Price:** variable (reference: $0.01) · **Modes:** sync

Find the feed ids for an area or an agency before calling source_status, records_list or records_changes.

## Pricing

- Depends on parameters ().

Formula: `output.data?.alexandria != nil ? 0.0 : (0.01)`

## Call it

[Set your API key](https://sandbaseai.github.io/cli/api-key/?model=mobilitydatabase%2Ffeeds-search#format) and [check authentication](https://sandbaseai.github.io/cli/api-key/?model=mobilitydatabase%2Ffeeds-search#sdk) first. Choose one example. Live calls may use quota or credits.

Modes: sync (default `sync`). Only pass `mode` values listed here. The SDKs' `run()` waits for async results; `submit()` + `wait()` split the two steps.

**curl**

```bash
curl https://api.sandbase.ai/v1/run \
  -H "Authorization: Bearer $SANDBASE_API_KEY" -H 'Content-Type: application/json' \
  -d '{"model": "mobilitydatabase/feeds-search"}'
```

**Python** ([sdk/python](../../../sdk/python))

```python
from sandbase import SandBase

result = SandBase().run('mobilitydatabase/feeds-search', {})
print(result["output"] if result.get("output") is not None else result.get("outputs", result))
```

**TypeScript / JavaScript** · [Build the SDK](../../../sdk/typescript) and save as `example.mjs` in `sdk/typescript`. Run with `node example.mjs`.

```js
import { SandBase } from "./dist/index.js";

const result = await new SandBase().run("mobilitydatabase/feeds-search", {});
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
	result, err := c.Run(ctx, "mobilitydatabase/feeds-search", sandbase.Params{})
	if err != nil {
		log.Fatal(err)
	}
	if err := json.NewEncoder(os.Stdout).Encode(result); err != nil {
		log.Fatal(err)
	}
}
```

Same call via the path form: `POST /v1/api/mobilitydatabase/feeds-search` with the body above minus `model`.

## Parameters

| name | type | required | description |
|---|---|---|---|
| `q` | string |  | Full-text query over provider, feed name and location (`/v1/search`, GTFS schedule feeds only). Cannot be combined with the geographic or provider filters, which that endpoint ignores.  |
| `bbox` | object |  | Filter by the latest dataset's bounding box (dataset_latitudes / dataset_longitudes).  |
| `limit` | number |  | Page size; default 20.  |
| `offset` | number |  | Items to skip; default 0.  |
| `status` | array |  | With `q` only: restrict the full-text search to these feed statuses; default active.  |
| `provider` | string |  | Provider (agency) name, matched by the catalog as a substring.  |
| `is_official` | boolean |  | Only feeds the catalog marks as official (published by the agency itself).  |
| `country_code` | string |  | ISO 3166-1 alpha-2 country code, e.g. US. Pattern: ^[A-Za-z]{2}$.  |
| `municipality` | string |  | City or county name as the catalog spells it, e.g. Billings.  |
| `subdivision_name` | string |  | State, province or region name as the catalog spells it, e.g. Montana.  |
| `bounding_filter_method` | string |  | How a feed's bounding box must relate to `bbox`; default partially_enclosed.  |

## Details

This API searches the GTFS schedule feed catalog and returns feed metadata, including agency provider names, geographic coverage, source download URLs, and validation summaries of the latest mirrored dataset. It accepts geographic filters such as country code, municipality, subdivision name, and bounding boxes, or a standalone full-text search string. All results are delivered in pages controlled by limit and offset parameters.

### Use cases

- Look up feed identifiers for transit providers operating within a specific municipality or region.
- Discover official GTFS feeds published directly by verified transit agencies.
- Retrieve download links and hash checksums for the latest mirrored transit schedule datasets.
- Locate active public transit feeds operating within a geographic bounding box.

### Request

```bash
curl -X POST "https://api.sandbase.ai/v1/api/mobilitydatabase/feeds-search" \
  -H "Authorization: Bearer $SANDBASE_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{}'
```

The result is returned in `outputs[0].data`.

### Parameters

| Name | Type | Required | Description |
|---|---|---|---|
| `bbox` | object | No | Filter by the latest dataset's bounding box (dataset_latitudes / dataset_longitudes). |
| `bounding_filter_method` | string | No | How a feed's bounding box must relate to `bbox`; default partially_enclosed. |
| `country_code` | string | No | ISO 3166-1 alpha-2 country code, e.g. US. Pattern: ^[A-Za-z]{2}$. |
| `is_official` | boolean | No | Only feeds the catalog marks as official (published by the agency itself). |
| `limit` | number | No | Page size; default 20. |
| `municipality` | string | No | City or county name as the catalog spells it, e.g. Billings. |
| `offset` | number | No | Items to skip; default 0. |
| `provider` | string | No | Provider (agency) name, matched by the catalog as a substring. |
| `q` | string | No | Full-text query over provider, feed name and location (`/v1/search`, GTFS schedule feeds only). Cannot be combined with the geographic or provider filters, which that endpoint ignores. |
| `status` | array<string> | No | With `q` only: restrict the full-text search to these feed statuses; default active. |
| `subdivision_name` | string | No | State, province or region name as the catalog spells it, e.g. Montana. |

### Example response

Real response for the request above, trimmed: lists keep their first item and long strings are cut.

```json
{
  "feed_count": 20,
  "feeds": [
    {
      "bounding_box": {
        "maximum_latitude": 41.312688620846,
        "maximum_longitude": -92.374030358351,
        "minimum_latitude": 40.993499836155,
        "minimum_longitude": -92.669851610855
      },
      "data_type": "gtfs",
      "external_ids": [
        {
          "external_id": "10-15-transit/936",
          "source": "transitfeeds"
        }
      ],
      "feed_name": "",
      "id": "mdb-195",
      "is_official": true,
      "latest_dataset": {
        "agency_timezone": "America/Chicago",
        "downloaded_at": "2026-08-21T00:00:47.858940Z",
        "hash": "09672a824f19b80eead0c3c71aaad1c58dbad9ef4a7f17cbf200f2f751a03d06",
        "hash_md5": "8de2687f4e8dca446a6b3173449e5bde",
        "hosted_url": "https://files.mobilitydatabase.org/mdb-195/mdb-195-202608210000/mdb-195-202608210000.zip",
        "id": "mdb-195-202608210000",
        "service_date_range_end": "2027-03-02T05:59:00Z",
        "service_date_range_start": "2026-08-20T05:00:00Z",
        "unzipped_folder_size_mb": 0.38,
        "validation_report": {
          "features": [
            "Continuous Stops"
          ],
          "total_error": 0,
          "total_info": 0,
          "total_warning": 63,
          "validated_at": null,
          "validator_version": null
        },
        "zipped_folder_size_mb": 0.07
      },
      "locations": [
        {
          "country": "United States",
          "country_code": "US",
          "municipality": "Wapello County",
          "subdivision_name": "Iowa"
        }
      ],
      "provider": "10-15 Transit",
      "publication_id": "mdb-195-202608210000",
      "reliability_seal": {
        "earned_at": "2026-08-27T04:00:08.316899Z",
        "evaluated_at": "2026-12-28T09:00:16.618044Z",
        "has_seal": true,
        "lost_at": null
      },
      "retrieved_at": "2026-12-28T15:54:17Z",
      "source_info": {
        "authentication_info_url": "",
        "authentication_type": 0,
        "license_id": null,
        "license_url": "",
        "producer_url": "https://data.trilliumtransit.com/gtfs/10-15transit-ia-us/10-15transit-ia-us.zip"
      },
      "source_record_id": "mdb-195",
      "source_url": "https://mobilitydatabase.org/feeds/gtfs/mdb-195",
      "status": "active"
    }
  ],
  "next_offset": 20,
  "observed_at_ms": 1798473257545,
  "retrieved_at": "2026-12-28T15:54:17Z",
  "source_url": "https://api.mobilitydatabase.org/v1/gtfs_feeds?limit=20&offset=0",
  "total": null
}
```

### Response fields

| Field | Meaning |
|---|---|
| `feed_count` | Number of feed records returned in the current response page. |
| `feeds[].id` | Unique catalog identifier for the feed, such as mdb-195. |
| `feeds[].provider` | Name of the transit agency or organization that operates or supplies the feed. |
| `feeds[].status` | Operational state of the feed, such as active or inactive. |
| `feeds[].is_official` | Boolean flag indicating whether the feed is published directly by the agency. |
| `feeds[].locations[].country_code` | Two-letter ISO 3166-1 alpha-2 country code representing the service area. |
| `feeds[].source_info.producer_url` | Original direct URL where the producer publishes the raw GTFS schedule archive. |
| `feeds[].latest_dataset.hosted_url` | Download URL for the mirrored GTFS schedule ZIP file cached by the database. |
| `feeds[].latest_dataset.service_date_range_start` | ISO 8601 UTC timestamp marking the beginning of the active service schedule. |
| `next_offset` | Offset value to pass in subsequent requests to fetch the next page of results. |

### Notes

- The full-text query parameter q overrides and ignores geographic and provider filters.
- Results use offset-based pagination configured with limit (default 20) and offset (default 0).
- Feed identifiers returned in feeds[].id can be used to query dataset availability in [mobilitydatabase/source-status](source-status.md) and inspect feed contents in [mobilitydatabase/records-list](records-list.md).
- Data comes from MobilityData Mobility Database and is returned as the source publishes it.

### Pricing

$0.01 per successful call. Failed calls are not charged.

---
Machine-readable: [`catalog/models/mobilitydatabase/feeds-search.json`](../../../catalog/models/mobilitydatabase/feeds-search.json) · Store page: https://www.sandbase.ai/model/mobilitydatabase/feeds-search
